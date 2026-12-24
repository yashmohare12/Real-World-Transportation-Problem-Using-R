# Real-World-Transportation-Problem-Using-R
Imagine you are working as a Logistics Manager for a manufacturing company. 
Your responsibility is to transport products from factories to warehouses while minimizing the total transportation cost.


The company has the following information:

Available supply at factories
Factory	Available units
Delhi	500
Mumbai	600
Chennai	400
Total	1,500
Demand at warehouses
Warehouse	Required units
Jaipur	400
Hyderabad	700
Bangalore	400
Total	1,500
Transportation cost per unit (₹)
Factory	Jaipur	Hyderabad	Bangalore
Delhi	4	6	8
Mumbai	7	5	6
Chennai	8	7	3
The management wants to know:

How many units should be transported from each factory to each warehouse to minimize total transportation cost?


<img width="1280" height="800" alt="Screenshot 2026-12-24 at 9 15 30 AM" src="https://github.com/user-attachments/assets/82d4000d-013e-4342-be4d-027c18b071b5" />
<img width="591" height="400" alt="Screenshot 2026-12-24 at 9 16 48 AM" src="https://github.com/user-attachments/assets/62bd6f85-fba2-4b8f-8f9e-023e283b427e" />

library(lpSolve)

# 1. Transportation cost matrix
cost <- matrix(c(
  4, 6, 8,
  7, 5, 6,
  8, 7, 3
), nrow = 3, byrow = TRUE)

# 2. Supply and demand
supply <- c(500, 600, 400)
demand <- c(400, 700, 400)

# 3. Constraints
constraints <- rbind(
  c(1,1,1,0,0,0,0,0,0),
  c(0,0,0,1,1,1,0,0,0),
  c(0,0,0,0,0,0,1,1,1),
  c(1,0,0,1,0,0,1,0,0),
  c(0,1,0,0,1,0,0,1,0),
  c(0,0,1,0,0,1,0,0,1)
)

rhs <- c(supply, demand)

# 4. Optimization
result <- lpSolve::lp(
  direction = "min",
  objective.in = as.vector(t(cost)),
  const.mat = constraints,
  const.dir = rep("=", 6),
  const.rhs = rhs
)

# 5. Check optimization status
print(result$status)

# 6. Create allocation matrix
allocation <- matrix(
  result$solution,
  nrow = 3,
  byrow = TRUE
)


rownames(allocation) <- c("Delhi", "Mumbai", "Chennai")
colnames(allocation) <- c("Jaipur", "Hyderabad", "Bangalore")

# 7. Display results
print(allocation)

# 8. Minimum transportation cost
print(result$objval)







<img width="386" height="240" alt="Screenshot 2026-12-24 at 9 16 01 AM" src="https://github.com/user-attachments/assets/80f77497-bcc5-4cd0-b58f-e0e3b1d73740" />

















7. Where can you apply this in real life?


E-commerce companies

Distributing products from fulfillment centres to delivery hubs.




Dairy companies

Distributing milk from processing plants to regional depots.




Cement companies

Transporting cement from factories to construction markets.

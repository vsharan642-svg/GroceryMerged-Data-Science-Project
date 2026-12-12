# Grocery_Image_Classification – Data Science Project

## Project Overview
This project focuses on analyzing a grocery image dataset containing 104 different grocery classes. It uses Python libraries to perform data collection, preprocessing, statistical analysis, normalization, and data visualization.

## Dataset Information
The GroceryMerged dataset combines two publicly available datasets:

1. Grocery Store Dataset – Klasson et al. (2019).
2. Freiburg Groceries Dataset – Jund et al. (2016).

**Dataset Summary:**
- Total Records: 18,942
- Total Classes: 104
- Training Records: 15,975
- Validation Records: 1,978
- Testing Records: 989

## Project Workflow

1. **Data Collection:** Imported and combined the dataset CSV files.
2. **Data Preprocessing:** Checked missing values and duplicate records.
3. **Statistical Analysis:** Calculated mean, median, mode, and standard deviation.
4. **Frequency Distribution:** Analyzed class, source, and category frequencies.
5. **Data Normalization:** Applied Min-Max Scaling and Standardization.
6. **Data Visualization:** Created graphs to understand the dataset.

## Visualizations
The project includes:
- Pie Chart
- Histogram
- Bar Chart
- Heatmap
- Line Graph
- Scatter Plot

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Files
- `train.csv` – Training dataset
- `val.csv` – Validation dataset
- `test.csv` – Testing dataset
- `classes.csv` – Class information
- `Grocery Image Classification.ipynb` – Project notebook
- `Grocery_Image_Classification_Report.pdf` – Project report
- Graph images and analysis output files

## How to Run the Project

Clone this repository:

```bash
git clone https://github.com/vsharan642-svg/GroceryMerged-Data-Science-Project.git
```

Install the required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `Grocery Image Classification.ipynb` and run the cells in order.

## Future Improvements
- Develop a CNN-based grocery image classification model.
- Implement MobileNetV2 or ResNet50.
- Evaluate model accuracy and performance.
- Build a grocery image prediction application.

## References
1. Klasson, M., Zhang, C., and Kjellström, H. (2019). *A Hierarchical Grocery Store Image Dataset with Visual and Semantic Labels.*
   - https://github.com/marcusklasson/GroceryStoreDataset
   - https://arxiv.org/abs/1901.00711

2. Jund, P., Abdo, N., Eitel, A., and Burgard, W. (2016). *The Freiburg Groceries Dataset.*
   - https://arxiv.org/abs/1611.05799

## Author
**Sharan V**  
B.Tech – Computer Science and Engineering (AI & ML)  
GitHub: https://github.com/vsharan642-svg

---
**Project Category:** Data Science | Exploratory Data Analysis | Data Visualization | Image Classification
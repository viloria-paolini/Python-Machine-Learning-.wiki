Welcome to the Python-Machine-Learning- wiki!

Steps:
1. Import the Data
2. Clean the Data
3. Split the Data into Training / Test Sets
4. Create a Model
5. Train the Model
6. Make Predictions
7. Evaluate and Improve 

Libraries used for Machine Learning
1. Numpy
2. Pandas 
3. MatPlotLib
4. Scikit-Learn 

`#Import the Data`

`import pandas as pd`
`from sklearn.tree import DecisionTreeClassifier `
`from sklearn.model_selection import train_test_split`
`from sklearn.metrics import accuracy_score`

`music_data = pd.read_csv('music 2.csv')`

`#cleaning Data`

`#Ask the Model to Predict `

`X = music_data.drop(columns=['genre'])`
`Y = music_data['genre']`
`X_train, X_test, Y_train, Y_test = train_test_split(X, Y, test_size=0.2)`

`#Build the Model `
`#Decision Tree `

`model = DecisionTreeClassifier()`
`model.fit(X_train, Y_train)`
`predictions = model.predict(X_test)`
`score = accuracy_score(Y_test, predictions) #Return a score to measure the accuracy of the script.`

The file Used to create this model is available in Google Drive Link here! 








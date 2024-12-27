순서와 상관 o 뽑는다면 -> 순열
순서와 상관 x 뽑는다면 -> 조합

### 순열

문제에서 순서를 재배치하여 ~한 순서의 max 값을 -> 순열

do while과 next_permutation 활용하기  

```c++
vector<int> intArray = { 2, 1, 3, 5, 7 };
int n = 5;
int k = 3;
void permutation()
{
	sort(intArray.begin(), intArray.end());
	do
	{		
		////if choose two element..
		//for (int i = 0; i < 2; i++)
		//{
		//	cout << intArray[i];
		//}

		for (int element : intArray)
		{
			cout << element << "\n";
		}

	} while (next_permutation(intArray.begin(), intArray.end()));
}
```

### 조합

조합은 순서 상관없이 몇명을 다양하게 뽑을 때 사용함

재귀 방식과 반복문 방식이 있음.

```c++
int n = 5;
int k = 3;
//pick k out of n
void combie(int pivot, vector<int> selectedIndexes)
{
	if (selectedIndexes.size() == k)
	{
		printVector(selectedIndexes);
		return;
	}

	for (int i = pivot + 1; i < n; i++)
	{
		selectedIndexes.push_back(i);
		combie(i, selectedIndexes);
		selectedIndexes.pop_back();
	}
}

//If k is 3, it is a 3 - nested loop, and if it is 2, it is a 2 - nested loop.
void combieLoop()
{
	for (int i = 0; i < n; i++)
	{
		for (int j = 0; j < i; j++)
		{
			for (int k = 0; k < j; k++)
			{
				cout << i << " : " << j << " : " << k << "\n";
			}
		}
	}
}
```

일반적으론 재귀지만 nCk에서 n이 작으면 중첩반복문도 괜찮. 둘이성능 비교해보기.




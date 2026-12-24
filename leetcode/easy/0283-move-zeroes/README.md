# Move Zeroes

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

Given an integer array `nums`, move all `0`'s to the end of it while maintaining the relative order of the non-zero elements.

 **Note** that you must do this in-place without making a copy of the array.

 

Original
Python
 **Example 1:** 

```
Input: nums = [0,1,0,3,12]
Output: [1,3,12,0,0]

```

 **Example 2:** 

```
Input: nums = [0]
Output: [0]

```

 

 **Constraints:** 

- `1 <= nums.length <= 104`
- `-231 <= nums[i] <= 231 - 1`

 

 **Follow up:** Could you minimize the total number of operations done?

## Solution

**Language:** Python  
**Runtime:** 2 ms (beats 99.58%)  
**Memory:** 13.4 MB (beats 75.62%)  
**Submitted:** 2026-12-24T03:51:34.593Z  

```py
class Solution(object):
    def moveZeroes(self, nums):
        """
        :type nums: List[int]
        :rtype: None Do not return anything, modify nums in-place instead.
        """
        j=0
        for i in nums:
            if i!=0:
                nums[j]=i
                j+=1

        while( j<len(nums)):
            nums[j]=0
            j+=1          
```

---

[View on LeetCode](https://leetcode.com/problems/move-zeroes/)
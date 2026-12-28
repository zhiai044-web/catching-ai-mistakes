# Catching an AI's confident mistakes without reading the code

**Status: research plan. The study has not started, so there are no results here yet.**

## Question

How can a person who cannot read the code still catch an AI's confident mistakes? This is a small, everyday case of scalable oversight.

## Plan

I will take tasks whose correct answer can be computed, plant known errors in some of them, and compare what each method misses:

1. the same model reviewing its own work;
2. a fresh instance that sees only the result;
3. several independent versions compared with each other;
4. automatic tests that were themselves checked by breaking the program on purpose.

## What I will count

- missed errors
- false alarms
- tokens spent per error caught

I will also note which decisions a non-programmer can make and which they cannot.

## Output

A short write-up with the tasks, the planted errors and the numbers, including where the method fails.

Only publicly available models will be used. AI help was used to write this page.

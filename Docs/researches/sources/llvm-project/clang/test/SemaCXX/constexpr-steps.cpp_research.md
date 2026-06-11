# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-steps.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-steps.cpp`
Purpose: validates `-fconstexpr-steps` accounting using a documented loop-body cost model. `steps(n)` is designed so `MAX - 4` succeeds and `MAX - 3` fails. Integration role is step-budget boundary testing; risk is any change in internal statement-counting policy.

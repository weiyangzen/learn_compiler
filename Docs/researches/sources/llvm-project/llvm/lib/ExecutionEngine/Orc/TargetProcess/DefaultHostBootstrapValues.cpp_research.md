# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/DefaultHostBootstrapValues.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/DefaultHostBootstrapValues.cpp`
Purpose: populates default bootstrap symbols/maps for host-process services. It exports EH-frame registration/deregistration and GDB JIT-loader allocation actions, and on Apple sets a bootstrap map flag when libunwind dynamic-section lookup is unavailable. Dependencies are shared bridge names, GDB loader hook, EH-frame wrappers, and `dlsym`. Study note: comments already question whether some bootstrap symbols should be set on Windows, so platform policy here is intentionally provisional.

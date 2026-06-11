# Research: sources/llvm-project/clang/test/AST/ast-print-openacc-combined-construct.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-openacc-combined-construct.cpp`
AST-printer regression for OpenACC combined compute+loop pragmas under `-fopenacc`. It stress-tests canonical printing for `parallel/serial/kernels loop` with a very broad clause matrix (`dtype/device_type`, `self/if/default`, mapping clauses, `async/wait`, `collapse/tile`, `gang/worker/vector`, reductions), using `get_value`, `iPtr`, `array`, and `arrayPtr` as operands; role is to lock pragma spelling/order after parse normalization, and risk is high brittleness to printer formatting or clause-order changes, especially around deprecated aliases and duplicated gang forms.

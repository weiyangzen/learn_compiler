# Research: sources/llvm-project/llvm/examples/OptSubcommand/CMakeLists.txt

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OptSubcommand/CMakeLists.txt`
CMake wiring for a TableGen-driven option parser example: `Opts.td` is converted into `Opts.inc` with `-gen-opt-parser-defs`, then the generated header is added privately to `OptSubcommand`. Link components are only `Support` and `Option`, showing this example is about CLI parsing infrastructure, not IR/JIT.

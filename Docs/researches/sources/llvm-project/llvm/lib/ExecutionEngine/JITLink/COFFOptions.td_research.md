# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/COFFOptions.td

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/COFFOptions.td`
Defines the small option grammar used for `.drectve` parsing. It introduces slash/dash-prefixed flag classes and currently declares `export`, `alternatename`, and `incl` (`include:`). Integration role is build-time only: TableGen expands this into `COFFOptions.inc` consumed by the parser. Study note: the option surface here is intentionally tiny relative to full `link.exe` behavior, so parser coverage is deliberately selective.

# Research: sources/llvm-project/clang/lib/Basic/Targets/OSTargets.h

Source group: `group-004854-6af209596628`
Grouped report: `Docs/researches/groups/group-004854-6af209596628_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/OSTargets.h`
Defines the template composition layer that combines an architecture target with OS-specific policy via `OSTargetInfo` and many derived wrappers (`DarwinTargetInfo`, `LinuxTargetInfo`, `WindowsTargetInfo`, `OHOSTargetInfo`, `WASI*`, etc.). Important symbols are the per-OS `getOSDefines` overrides plus constructor-time mutations of TLS support, `MCountName`, type widths, C++ ABI choice, alignment, and platform version/name tracking. Integration role is central: this header is how Clang builds most concrete arch+OS target infos; risks are the large amount of constructor side effect and the spread of ABI policy across many templates instead of a single table-driven source.

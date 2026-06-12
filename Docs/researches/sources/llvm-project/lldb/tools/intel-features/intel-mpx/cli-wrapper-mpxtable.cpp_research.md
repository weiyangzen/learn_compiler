# Research: sources/llvm-project/lldb/tools/intel-features/intel-mpx/cli-wrapper-mpxtable.cpp

## Purpose

`cli-wrapper-mpxtable.cpp` implements LLDB CLI commands for inspecting and editing Intel MPX bound-table entries.

## Important APIs and Data Structures

- `MPXPluginInitialize` registers multiword command `mpx-table` with `show` and `set` subcommands.
- `GetInitInfo` validates target/frame/architecture, reads `BNDCFGU`, and resolves the pointer argument from the selected frame.
- `GetBTEntryAddr` computes bound-directory and bound-table entry addresses for x86 and x86_64.
- `GetBTEntry` reads and prints lower bound, complemented upper bound, pointer value, and metadata.
- `SetBTEntry` writes new lower/upper bounds.
- `MPXTableShow` and `MPXTableSet` implement `SBCommandPluginInterface`.

## Control Flow

Command execution validates argument count and debugger/target/frame state, checks x86/x86_64 support, reads `bndcfgu`, resolves the user pointer, computes the bound-table entry from MPX masks/shifts, then reads or writes target memory through `SBProcess`. Show decodes four address-sized fields and prints them; set parses hex bounds and writes the first two fields, storing upper bound as ones-complement.

## Dependencies

Depends on LLDB SB APIs for commands, targets, process memory, frames, registers, values, data, and return objects; LLVM `Triple` for architecture selection; C library `strtoul`/`errno`; and MPX register/memory layout assumptions.

## Integration Points

Loaded through `lldbIntelFeatures` and exposed to users as `mpx-table show <pointer>` and `mpx-table set <pointer> <lower bound> <upper bound>`. The test files under `intel-mpx/test` validate plugin behavior in an LLDB session.

## Risks

The code assumes MPX register availability and kernel/user MPX management support. Memory reads/writes can fail for invalid bound directory/table entries. In `MPXTableSet`, the upper-bound parse failure checks `endptr == arg[1]` instead of `arg[2]`, so some malformed upper-bound strings may be misclassified. `std::strtoul` may be narrower than `uint64_t` on some platforms.

## Test and Build Signals

Build signals include Linux x86/x86_64 builds with `liblldb`, LLVM TargetParser, and MPX support. Runtime signals include plugin command registration, successful `show` output at breakpoints, rejected out-of-scope pointers, and successful `set` followed by matching `show` values.

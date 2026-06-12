# Research: sources/linux/scripts/gdb/linux/symbols.py

## Purpose
`symbols.py` implements `lx-symbols`, which reloads kernel, module, and optional BPF symbols into GDB for a running or dumped Linux target.

## Important APIs/Data Structures
`LoadModuleBreakpoint` refreshes symbols when modules load. `LxSymbols` tracks module search paths, discovered module files, loaded modules, BPF monitors, loaded BPF programs, and temporary BPF debug objects. Helper functions handle s390 vmcore offsets and decompressor transition logic.

## Control Flow
`invoke()` parses paths and `-bpf`, clears previous monitors, reloads all symbols, and installs module/BPF monitors when supported. `load_all_symbols()` drops current symbols, reloads vmlinux with any kernel offset, iterates loaded modules, restores breakpoint enabled states, and initializes BPF state. `load_module_symbols()` finds a matching `.ko`/`.ko.debug`, computes section arguments from module section attributes, adjusts s390 PLT offsets, and runs `add-symbol-file`.

## Dependencies
The module depends on GDB breakpoint/symbol commands, filesystem walking, `linux.modules`, `linux.utils`, `linux.constants`, and `linux.bpf`. It also uses qemu physical memory mode for s390 vmcore information.

## Integration Points
It is imported by `vmlinux-gdb.py` and uses `modules.py` for module enumeration. It coordinates live module symbol refresh and optional BPF JIT symbol loading.

## Risks
Reloading symbols can temporarily disable breakpoints, so state restoration is important. Module filename matching assumes conventional `.ko` naming with underscore/hyphen normalization. s390 offset handling and BPF debug-object lifecycle are target-sensitive.

## Test/Build Signals
Test with `lx-symbols [path]` on kernels with and without modules, then load a module and confirm automatic refresh. With `-bpf`, validate symbol load/unload for JITed BPF programs. s390 paths need separate vmcore/decompressor checks.

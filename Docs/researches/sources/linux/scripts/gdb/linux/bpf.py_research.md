# Research: sources/linux/scripts/gdb/linux/bpf.py

## Purpose
`bpf.py` provides GDB-side helpers for BPF JIT symbols and BPF programs. It can list live BPF kernel symbols/programs, monitor add/remove events with breakpoints, and generate temporary debug object files with line information for JITed BPF code.

## Important APIs/data structures
- Cached types include `struct bpf_ksym` and `struct bpf_prog` when relevant config constants are enabled.
- `list_ksyms()` walks `bpf_kallsyms`; `list_progs()` walks `prog_idr` and subprogram arrays.
- `KsymMonitor` and `ProgMonitor` install internal breakpoints to notify add/remove callbacks.
- `LInfoIter` walks BTF line info and JITed line offsets.
- `generate_debug_obj(ksym, prog)` emits assembly bytes plus `.file`/`.loc` directives and assembles a temporary object.

## Control flow
The list functions return empty lists when the kernel config lacks required BPF support. Monitors create add/remove breakpoints and notify initial state. Debug-object generation reads JIT code bytes, writes a temporary assembly file, adds line markers as offsets match, invokes `as`, and returns the temporary object or `None` if no assembler is present.

## Dependencies
It depends on GDB Python, `json`, `subprocess`, `tempfile`, generated `linux.constants`, and sibling modules `lists`, `radixtree`, and `utils`. It also depends on the system assembler for debug object generation.

## Integration points
Other GDB scripts can use the monitors to load/unload BPF JIT symbols dynamically. The generated object files integrate BTF line info with normal debugger symbolization.

## Risks
Kernel struct layouts and config options control availability. Temporary files must stay alive while GDB uses them. Reading JIT memory and BTF line info assumes valid live kernel pointers.

## Test/build signals
Signals include non-empty symbol/program lists on BPF-enabled kernels, breakpoint callbacks firing on BPF load/unload, and temporary objects accepted by GDB with expected source line mappings.

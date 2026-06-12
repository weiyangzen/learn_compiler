# Research: sources/linux/samples/bpf/Makefile.target

## Purpose
Provides generic kbuild rules for building BPF sample userspace executables from `tprogs-y`.

## Important APIs/Data Structures
Defines derived lists `tprog-csingle`, `tprog-cmulti`, and `tprog-cobjs`; command macros `cmd_tprog-csingle`, `cmd_tprog-cmulti`, and `cmd_tprog-cobjs`; and uses `TPROGS_CFLAGS`, `TPROGS_LDFLAGS`, `TPROGS_LDLIBS`, and per-target `TPROGLDLIBS_*`.

## Control Flow
It splits sample tools into single-source executables and multi-object executables, prefixes paths with `$(obj)`, builds objects from `$(src)/%.c`, and links final binaries through kbuild `if_changed` dependency tracking.

## Dependencies
Depends on parent Makefile populating `tprogs-y`, per-program object lists, flags, libraries, and kbuild variables such as `obj`, `src`, `depfile`, and `FORCE`.

## Integration Points
Included by `samples/bpf/Makefile`, where BPF-specific flags and libbpf libraries are supplied. It is derived from host build rules but targets sample binaries meant to run on the target board.

## Risks
Incorrect `*-objs` naming leads to missing objects or single/multi program misclassification. Cross-builds depend on the parent providing appropriate compiler and sysroot flags.

## Test/Build Signals
Successful compilation of single-source samples like `sock_example` and multi-object samples like `hbm` confirms these rules. Kbuild dependency files should be generated via `-Wp,-MD,$(depfile)`.

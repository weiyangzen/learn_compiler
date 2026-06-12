# Research: sources/linux/arch/xtensa/kernel/syscalls/Makefile

**Purpose**
Generates Xtensa syscall-number and syscall-table headers from `syscall.tbl` for both uapi and kernel consumers.

**Important APIs/Data Structures**
- Targets `arch/.../include/generated/uapi/asm/unistd_32.h` and `arch/.../include/generated/asm/syscall_table.h`.
- Commands `cmd_syshdr` and `cmd_systbl` invoking `scripts/syscallhdr.sh` and `scripts/syscalltbl.sh`.

**Control Flow**
During the build, Kbuild ensures the generated include directories exist, then runs the shell helpers against `syscall.tbl` to emit the public numbering header and the kernel syscall dispatch table header. Those generated files are added to `targets` so incremental builds track them.

**Dependencies**
- Kbuild variables such as `SRCARCH`, `CONFIG_SHELL`, `$(srctree)`, and `FORCE`.
- Input file `syscall.tbl` plus generic scripts under `scripts/`.

**Integration Points**
- Feeds `kernel/syscall.c` and all Xtensa users of `__NR_*` or `sys_call_table` declarations.
- Because one output is under generated uapi headers, it also affects userspace-visible syscall numbering.

**Risks**
- If the generated headers go stale or the table format changes, the architecture can compile against mismatched syscall numbers.
- The file does no validation beyond whatever the generic scripts enforce.

**Test/Build Signals**
- Build signal: all meaningful behavior is in generated-header side effects and Kbuild dependency tracking.
- No runtime signal; correctness is inferred from successful header generation and consistent syscall dispatch.

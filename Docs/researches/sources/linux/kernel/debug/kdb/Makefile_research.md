# Research: sources/linux/kernel/debug/kdb/Makefile

## Purpose
This Makefile builds the KDB frontend objects and generates the compiled-in KDB command table from the `kdb_cmds` text file.

## Important APIs and Data Structures
- `obj-y` includes KDB core objects: I/O, main command handling, support helpers, backtrace, generated command table, breakpoint handling, and debugger bridge.
- `obj-$(CONFIG_KDB_KEYBOARD)` optionally adds keyboard input support.
- `clean-files := gen-kdb_cmds.c` registers the generated file for cleanup.
- `cmd_gen-kdb` is an AWK script that transforms command text into `__initdata` C strings and a `kdb_cmds[]` array.

## Control Flow
Kbuild compiles the listed KDB objects whenever the parent directory recurses into `kdb/`. Before compiling `gen-kdb_cmds.o`, the rule reads `kdb_cmds` and this Makefile, filters comments and blank lines, escapes quotes, emits one static string per command line, then emits a NULL-terminated `kdb_cmds[]` array.

## Dependencies
The file depends on Kbuild, AWK, the source file `kdb_cmds`, and configuration symbol `CONFIG_KDB_KEYBOARD`.

## Integration Points
The generated command table feeds KDB initialization. `kdb_bp.c` and `kdb_bt.c` are included through this object list, and KDB is included as a whole only when the top-level debug Makefile selects `obj-$(CONFIG_KGDB_KDB) += kdb/`.

## Risks
The AWK generator is sensitive to quoting and line formatting in `kdb_cmds`. Missing `gen-kdb_cmds.c` generation breaks command initialization. Adding new KDB source files requires updating `obj-y`; otherwise commands or support code may compile nowhere.

## Test and Build Signals
Build with `CONFIG_KGDB_KDB=y` should generate `gen-kdb_cmds.c` and compile all `obj-y` entries. `make clean` should remove the generated file. `CONFIG_KDB_KEYBOARD=y` should add `kdb_keyboard.o`.

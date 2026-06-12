# Research: sources/linux/kernel/debug/kdb/kdb_io.c

## Purpose
`kdb_io.c` implements KDB's polled console input and debugger-safe formatted output. It handles escape-key decoding, command-line editing, tab completion, KGDB remote protocol transition detection, pager prompts, optional logging to printk, and grep-like output filtering.

## Important APIs and Data Structures
- `kdb_getchar()` polls `kdb_poll_funcs[]` and normalizes console input into characters or KDB editing control codes.
- `kdb_getstr()` prints the prompt and delegates command-line editing to `kdb_read()`.
- `vkdb_printf()` and `kdb_printf()` format output into a static buffer, write it to debugger I/O and consoles, apply pager/grep behavior, and optionally mirror output to printk.
- `kdb_prompt_str`, `kdb_trap_printk`, and `kdb_printf_cpu` hold prompt and serialization state.
- The static `kdb_buffer`, `next_avail`, `size_avail`, and `suspend_grep` implement line accumulation for `| grep` and pager recursion.

## Control Flow
Input starts in `kdb_getstr()`, which stores the prompt, resets the output line counter, and calls `kdb_read()`. `kdb_read()` loops on `kdb_getchar()`, handles editing keys, command history control codes, tab completion via kallsyms, line termination, and hidden KGDB transition detection for packets such as `$?#3f` or `$qSupported`.

Output enters `vkdb_printf()`, which serializes writers by CPU using `cmpxchg()` and disabled local IRQs. It reads `LINES`, `COLUMNS`, and `LOGGING` KDB environment variables, formats into the static buffer, optionally filters full lines against `kdb_grep_string`, writes to gdbstub or KDB consoles, mirrors to printk when logging is enabled, updates pager line counts, and prompts for paging commands when the line budget is exhausted.

## Dependencies
The file depends on KDB environment helpers and grep state from `kdb_main.c`, symbol completion helpers from `kdb_support.c`, console infrastructure, KGDB debug I/O operations, `gdbstub_msg_write()`, `kdb_gdb_state_pass()`, NMI watchdog touch points, and architecture delay primitives.

## Integration Points
`kdb_main.c` uses `kdb_getstr()` and `kdb_printf()` for the interactive shell. The output path writes through KGDB's active debug console, all usable consoles, or the remote gdbstub depending on `dbg_kdb_mode` and `kgdb_connected`. Tab completion integrates with kallsyms via `kallsyms_symbol_complete()` and `kallsyms_symbol_next()`.

## Risks
The I/O path runs with other CPUs stopped or in exceptional contexts; console write callbacks may be re-entered and are only conditionally safe. `vkdb_printf()` uses fixed-size static buffers, so long formatted output can be truncated before printing. The grep accumulator assumes line-oriented output and can hold partial lines until a newline or prompt reset. Escape detection waits in polling loops without timer services, so responsiveness depends on polling sources and delay loops.

## Test/Build Signals
Build coverage requires KDB/KGDB console support. Runtime signals include editing with arrows/home/end/delete/backspace, symbol tab completion, pager interaction, `cmd | grep pattern`, `/` search at a pager prompt, `LOGGING=1`, KGDB remote attachment packets, and console output during oops/NMI paths.

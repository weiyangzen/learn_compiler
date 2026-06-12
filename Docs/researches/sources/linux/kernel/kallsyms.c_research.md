# Research: sources/linux/kernel/kallsyms.c

## Purpose
`kallsyms.c` provides in-kernel symbol lookup, address-to-name formatting, `/proc/kallsyms` iteration, and BPF iterator exposure for core kernel, module, ftrace, BPF, and kprobe symbols.

## Important APIs/Data Structures
- `kallsyms_expand_symbol()` expands compressed names from `kallsyms_names` using token tables.
- `get_symbol_offset()` uses 256-symbol markers to find compressed-name offsets.
- `kallsyms_lookup_name()`, `kallsyms_on_each_symbol()`, and `kallsyms_on_each_match_symbol()` expose name-based lookup and iteration.
- `kallsyms_lookup_size_offset()`, `kallsyms_lookup()`, and `lookup_symbol_name()` expose address-based lookup.
- `sprint_symbol()`, `sprint_symbol_build_id()`, `sprint_symbol_no_offset()`, `sprint_backtrace()`, and `sprint_backtrace_build_id()` format addresses for logs and stack traces.
- `struct kallsym_iter` tracks sequential iteration across built-in, module, ftrace-module, BPF, and kprobe symbol domains.

## Control Flow
Name lookup binary-searches `kallsyms_seqs_of_names`, expands candidate names, then walks adjacent duplicates to return the first matching address or all matching addresses. Address lookup binary-searches the sorted address table, rewinds aliases with the same address, and finds the next non-aliased symbol to calculate size and offset.

Formatting calls use `kallsyms_lookup_buildid()` under RCU, append offsets and optional module build IDs, and fall back to raw hexadecimal addresses. `/proc/kallsyms` opens a private iterator, caches whether values may be shown for the opener's credentials, and emits symbols through seq-file callbacks. With BPF syscall support, a `ksym` BPF iterator reuses the same iterator state and lets BPF programs consume each symbol.

## Dependencies
- Generated kallsyms arrays declared in `kallsyms_internal.h`.
- Symbol providers for modules, BPF, ftrace module allocations, and kprobes.
- Credential-sensitive `kallsyms_show_value()` policy from kallsyms infrastructure.
- Seq-file, procfs, RCU, BPF iterator, BTF ID, and optional KGDB/KDB integration.

## Integration Points
- Stack traces, oops reporting, KCSAN reporting, kprobes, tracing, and many debugging paths use the formatting and lookup exports.
- `/proc/kallsyms` is created at `device_initcall()` and is the user-visible symbol stream.
- `kdb_walk_kallsyms()` provides a symbol walk for KDB when `CONFIG_KGDB_KDB` is enabled.
- BPF iterator registration exposes `struct kallsym_iter` to BPF programs when `CONFIG_BPF_SYSCALL` is enabled.

## Risks
- Name expansion and offset walking must match the generated table encoding; off-by-one errors corrupt every lookup.
- Duplicate symbol names and aliased addresses are expected, so callers must not assume one name maps to one address.
- Address display is security-sensitive; `show_value` must be cached and applied consistently.
- Module names and build IDs are valid only under the intended RCU/reschedule rules.
- Large symbol tables make full iteration expensive; loops use `cond_resched()` to reduce scheduler latency.

## Test/Build Signals
- `kallsyms_selftest.c` directly validates lookup and iteration semantics when enabled.
- `/proc/kallsyms` readability and symbol masking are practical runtime checks.
- BPF iterator registration is gated by BTF/BPF config and fails only through initcall diagnostics.
- Formatting paths can be observed through stack traces, warning reports, and `%pS`/`%ps` users.

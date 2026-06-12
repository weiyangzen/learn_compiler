# Research: sources/linux/arch/x86/lib/msr.c

## Purpose
Provides local-CPU MSR utility helpers around allocation, safe read-modify-write, and tracepoint forwarding. It is a small convenience layer over lower-level `rdmsrq_safe()` and `wrmsrq_safe()` primitives.

## Important APIs/Data Structures
Exports `msrs_alloc()`, `msrs_free()`, `msr_set_bit()`, `msr_clear_bit()`, and, when tracepoints are enabled, `do_trace_write_msr()`, `do_trace_read_msr()`, and `do_trace_rdpmc()`. The main data structure is `struct msr`, especially its 64-bit `q` view used by `msr_read()` and `msr_write()`.

## Control Flow
`msrs_alloc()` allocates a per-CPU `struct msr` area and warns on failure; `msrs_free()` releases it. `msr_set_bit()` and `msr_clear_bit()` share `__flip_bit()`: validate bit index, safely read the MSR, modify a single bit, skip the write if the value is unchanged, then safely write back.

## Dependencies
Uses percpu allocation APIs, KVM export macros, and safe MSR accessors from `<asm/msr.h>`. Trace forwarding depends on `CREATE_TRACE_POINTS` and `<asm/msr-trace.h>`.

## Integration Points
The bit-flip helpers are exported specifically with `EXPORT_SYMBOL_FOR_KVM()`, showing intended use from virtualization code. The tracing wrappers bridge generic call sites to x86 MSR tracepoints when `CONFIG_TRACEPOINTS` is enabled.

## Risks
This file intentionally performs read-modify-write on hardware state, so concurrent writers elsewhere can race logically even if each access is individually safe. Returning `1` for "hardware accepted the write" rather than strict boolean success also matters for callers that distinguish "changed" from "already set".

## Test/Build Signals
No direct tests are embedded. Build signals include the conditional tracepoint section and export annotations; failures would likely appear as missing trace symbols or unresolved KVM exports.

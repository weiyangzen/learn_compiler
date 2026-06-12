# Research: sources/linux/arch/powerpc/include/asm/lv1call.h

## Purpose
Defines the PlayStation 3 LV1 hypervisor call interface in C-friendly form. It generates thin inline wrappers around underscored assembly implementations and declares a large table of LV1 service entry points.

## Important APIs/Data Structures
Important APIs are the macro families `LV1_*_ARG_DECL`, `LV1_*_ARGS`, and especially `LV1_CALL(name, in, out, num)`, which expands into an extern `_lv1_*` declaration plus an inline `lv1_*` wrapper. The bottom of the file enumerates concrete calls such as `lv1_allocate_memory`, `lv1_write_htab_entry`, `lv1_pause`, and many device/interrupt/repository services.

## Control Flow
Control flow is macro-generated. Callers invoke `lv1_<name>()`, the inline wrapper forwards arguments to `_lv1_<name>()`, and the assembly side provides the actual hypervisor transition. The comment explicitly notes that the macro is shared with `lv1call.S`, which redefines it to emit the low-level entry points.

## Dependencies
Dependencies are Linux integer types, export support, and coordinated assembly implementations. The interface assumes the PS3 LV1 ABI, including the exact argument-count conventions encoded by the macros.

## Integration Points
The header integrates with PS3 platform code, memory management, interrupt setup, repository access, and any subsystem that must issue LV1 hypervisor services without embedding raw call numbers.

## Risks
The major risk is macro/assembly mismatch. Because argument declarations and wrappers are generated mechanically, any discrepancy between the C-side `LV1_CALL` usage and the assembly-side implementation will affect a large number of calls at once.

## Test/Build Signals
Build signals should include PS3 platform builds that compile both the C wrappers and `lv1call.S`. Runtime validation should cover representative memory, interrupt, and repository LV1 calls to ensure argument marshaling remains correct.

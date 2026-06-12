# Research: sources/linux/arch/arm/mm/abort-ev4t.S

## Purpose
This file extends the ARMv4 early-abort path to Thumb-capable v4T CPUs. It preserves the ARMv4 flow while adding special Thumb instruction handling for fault classification.

## Important APIs/Data Structures
The exported entry point is `v4t_early_abort`. Its key dependency is the `do_thumb_abort` macro from `abort-macro.S`, which handles Thumb `LDRSB` semantics that would otherwise look like writes to the generic abort code.

## Control Flow
The handler reads FSR/FAR, invokes `do_thumb_abort` if `r5` indicates Thumb state, otherwise falls back to reading the ARM instruction from `r4`. It clears FSR bits 10 and 11, interprets ARM bit 20 as load/store state, sets bit 11 for stores, and branches to `do_DataAbort`.

## Dependencies
It depends on the same low-level ABI as `abort-ev4.S`, plus `abort-macro.S` for Thumb decoding. It still relies on external `do_DataAbort` and `uaccess_disable`.

## Integration Points
This backend is selected by `CONFIG_CPU_ABRT_EV4T`. It shares the common abort pipeline with the other backends but adds Thumb-awareness required by CPUs that select `CPU_THUMB_CAPABLE` in Kconfig.

## Risks
The same nested-fault risk from instruction fetch applies here. There is also a correctness risk if the Thumb-side macro is not kept aligned with the generic fault handler’s expectations about bit 11 encoding.

## Test/Build Signals
The primary build signal is inclusion under `CONFIG_CPU_ABRT_EV4T`. Runtime validation is seeing correct load/store classification for both ARM and Thumb data aborts on v4T-class processors.

# Research: sources/linux/arch/arm/include/debug/exynos.S

## Purpose
This assembly include supplies Samsung/Exynos UART debug path for the early ARM debug/uncompress path. These files are designed to be included by the low-level debug framework and provide tiny polling-based send routines, address constants, and in some cases SoC-specific register setup before the main kernel console exists.

## Important APIs/Data Structures
The important interfaces are assembly-visible constants and labels rather than C prototypes. In this file those are `S3C_ADDR_BASE`, `S3C_VA_UART`, `EXYNOS4_PA_UART`, `EXYNOS5_PA_UART`, `fifo_full`, `fifo_level`. The include set `<debug/samsung.S>` shows which external register definitions the stub relies on.

## Control Flow
The assembly control flow is a short polling sequence. A caller enters the low-level send routine, checks transmitter-ready/full bits using none in this file, emits one character to the data register, and optionally waits for an empty condition before returning. Where present, preamble code computes a physical/virtual UART base or enables clock/reset state before the poll/send loop.

## Dependencies
Direct header dependencies are `<debug/samsung.S>`. Preprocessor conditions `#if CONFIG_DEBUG_S3C_UART != 0` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the low-level debug framework via include composition and shared label conventions. It is typically pulled in from other ARM early-debug code alongside dependencies `<debug/samsung.S>`, and its register constants or polling loops are consumed before the normal serial driver stack is available.

## Risks
These stubs run very early and usually without full MMU, scheduler, or driver infrastructure. Risks include using the wrong UART base for a SoC variant, polling the wrong status bits, missing endianness handling, or assuming clocks/reset state that earlier boot code did not establish.

## Test/Build Signals
These files are usually exercised only in early boot or decompressor/debug-LL builds. Relevant signals are successful assembly under the platform config and observable low-level serial output before the full console is initialized.

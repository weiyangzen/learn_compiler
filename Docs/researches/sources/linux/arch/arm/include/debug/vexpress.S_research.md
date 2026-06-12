# Research: sources/linux/arch/arm/include/debug/vexpress.S

## Purpose
This assembly include supplies Versatile Express PL011 mapping path for the early ARM debug/uncompress path. These files are designed to be included by the low-level debug framework and provide tiny polling-based send routines, address constants, and in some cases SoC-specific register setup before the main kernel console exists.

## Important APIs/Data Structures
The important interfaces are assembly-visible constants and labels rather than C prototypes. In this file those are `DEBUG_LL_PHYS_BASE`, `DEBUG_LL_UART_OFFSET`, `DEBUG_LL_PHYS_BASE_RS1`, `DEBUG_LL_UART_OFFSET_RS1`, `DEBUG_LL_UART_PHYS_CRX`, `DEBUG_LL_VIRT_BASE`. The include set `<debug/pl01x.S>` shows which external register definitions the stub relies on.

## Control Flow
The assembly control flow is a short polling sequence. A caller enters the low-level send routine, checks transmitter-ready/full bits using none in this file, emits one character to the data register, and optionally waits for an empty condition before returning. Where present, preamble code computes a physical/virtual UART base or enables clock/reset state before the poll/send loop.

## Dependencies
Direct header dependencies are `<debug/pl01x.S>`. Preprocessor conditions `#if defined(CONFIG_DEBUG_VEXPRESS_UART0_DETECT)` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the low-level debug framework via include composition and shared label conventions. It is typically pulled in from other ARM early-debug code alongside dependencies `<debug/pl01x.S>`, and its register constants or polling loops are consumed before the normal serial driver stack is available.

## Risks
These stubs run very early and usually without full MMU, scheduler, or driver infrastructure. Risks include using the wrong UART base for a SoC variant, polling the wrong status bits, missing endianness handling, or assuming clocks/reset state that earlier boot code did not establish.

## Test/Build Signals
These files are usually exercised only in early boot or decompressor/debug-LL builds. Relevant signals are successful assembly under the platform config and observable low-level serial output before the full console is initialized.

# Research: sources/linux/arch/arm/include/debug/tegra.S

## Purpose
This assembly include supplies Tegra UART plus clock/reset bring-up path for the early ARM debug/uncompress path. These files are designed to be included by the low-level debug framework and provide tiny polling-based send routines, address constants, and in some cases SoC-specific register setup before the main kernel console exists.

## Important APIs/Data Structures
The important interfaces are assembly-visible constants and labels rather than C prototypes. In this file those are `UART_SHIFT`, `TEGRA_CLK_RESET_BASE`, `TEGRA_APB_MISC_BASE`, `TEGRA_UARTA_BASE`, `TEGRA_UARTB_BASE`, `TEGRA_UARTC_BASE`, `TEGRA_UARTD_BASE`, `TEGRA_UARTE_BASE`, `TEGRA_PMC_BASE`, `TEGRA_CLK_RST_DEVICES_L`. The include set `<linux/serial_reg.h>` shows which external register definitions the stub relies on.

## Control Flow
The assembly control flow is a short polling sequence. A caller enters the low-level send routine, checks transmitter-ready/full bits using none in this file, emits one character to the data register, and optionally waits for an empty condition before returning. Where present, preamble code computes a physical/virtual UART base or enables clock/reset state before the poll/send loop.

## Dependencies
Direct header dependencies are `<linux/serial_reg.h>`. Preprocessor conditions `#ifdef CONFIG_TEGRA_DEBUG_UART_AUTO_ODMDATA`, `#if defined(CONFIG_TEGRA_DEBUG_UARTA) || \`, `#if defined(CONFIG_TEGRA_DEBUG_UARTB) || \`, `#if defined(CONFIG_TEGRA_DEBUG_UARTC) || \`, `#if defined(CONFIG_TEGRA_DEBUG_UARTD) || \`, `#if defined(CONFIG_TEGRA_DEBUG_UARTE) || \`, `#if defined(ZIMAGE)` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the low-level debug framework via include composition and shared label conventions. It is typically pulled in from other ARM early-debug code alongside dependencies `<linux/serial_reg.h>`, and its register constants or polling loops are consumed before the normal serial driver stack is available.

## Risks
These stubs run very early and usually without full MMU, scheduler, or driver infrastructure. Risks include using the wrong UART base for a SoC variant, polling the wrong status bits, missing endianness handling, or assuming clocks/reset state that earlier boot code did not establish.

## Test/Build Signals
These files are usually exercised only in early boot or decompressor/debug-LL builds. Relevant signals are successful assembly under the platform config and observable low-level serial output before the full console is initialized.

# Research: sources/linux/arch/powerpc/sysdev/fsl_soc.h

## Purpose
Declares the public Freescale SoC helper interface used by other PowerPC code and defines the monitor-port and callback contract for platform DIU integration.

## Important APIs/Data Structures
The header exposes `get_immrbase()`, `fsl_get_sys_freq()`, `get_brgfreq()`, `get_baudrate()`, `fsl_hv_restart()`, and `fsl_hv_halt()`. The main data structures are `enum fsl_diu_monitor_port` and `struct platform_diu_data_ops`, which encapsulates platform-specific DIU pixel format, gamma, monitor-port, pixel-clock, validation, and bootmem-release hooks. When CPM/QE support is not enabled, inline stubs for `get_brgfreq()` and `get_baudrate()` return `-1`.

## Control Flow
There is no runtime logic here beyond config-dependent inline fallback behavior. The header mainly controls how callers bind to helpers compiled in `fsl_soc.c`.

## Dependencies
Depends on kernel build context, `asm/mmu.h`, and forward declarations for SPI/OF types referenced by downstream Freescale display and serial code.

## Integration Points
This header is the public interface between Freescale platform code and the common helper implementation. It also standardizes the DIU callback surface that framebuffer code can fill through the exported `diu_ops` object.

## Risks
The config-dependent inline stubs can hide missing platform support until runtime because callers still compile cleanly. Returning `-1` from frequency helpers is a weak contract and requires disciplined caller-side validation.

## Test/Build Signals
Build success is the main signal: include users must match the declared interfaces and config guards. There are no tests or generated artifacts in the header itself.

# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/include/soc.h

## Purpose
This header defines basic Broadcom SoC/backplane constants: the default enumeration base and common core control/status flags.

## Important APIs/Data Structures
It defines `SI_ENUM_BASE_DEFAULT`, core control flags `SICF_BIST_EN`, `SICF_PME_EN`, `SICF_CORE_BITS`, `SICF_FGC`, and `SICF_CLOCK_EN`, and core status flags `SISF_BIST_DONE`, `SISF_BIST_ERROR`, `SISF_GATED_CLK`, `SISF_DMA64`, and `SISF_CORE_BITS`.

There are no functions or structures.

## Control Flow
There is no runtime flow in this header. Low-level silicon/backplane code uses these constants while enabling clocks, forcing gated clocks, running BIST, checking DMA capability, or enumerating cores.

## Dependencies
The header has no explicit include dependencies. It expects users to include appropriate Linux types if they use the values in typed expressions.

## Integration Points
brcmsmac PMU and AI/SI utilities include this header for common core flags. Backplane setup and core reset paths use the constants when manipulating common core control and status registers.

## Risks
These bit definitions map directly to hardware registers. Incorrect values can prevent clock enable, misread BIST status, or select the wrong core bits. The file is intentionally minimal, so callers must know which registers accept control versus status flags.

## Test/Build Signals
Build low-level Broadcom silicon code that includes `soc.h`. Hardware tests should cover core reset/enable paths, BIST status reads, gated clock detection, and DMA64 capability checks.

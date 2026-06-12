# Research: sources/linux/drivers/virt/coco/tdx-guest/Kconfig

## Purpose
Defines the Intel TDX guest driver option for TDREPORT, Quote, and measurement-register access.

## Important APIs/Data Structures
`config TDX_GUEST_DRIVER` is a tristate prompt depending on `INTEL_TDX_GUEST`. It selects `TSM_REPORTS` and `TSM_MEASUREMENTS`.

## Control Flow
When enabled, the local Makefile builds `tdx-guest.o`, while selected shared TSM report and measurement infrastructure are also built.

## Dependencies
Requires Intel TDX guest platform support and shared TSM components.

## Integration Points
Sourced from top-level CoCo Kconfig. Note that the top-level CoCo Makefile recurses into the TDX directory under `CONFIG_INTEL_TDX_GUEST`, and this local Makefile gates the object under `CONFIG_TDX_GUEST_DRIVER`.

## Risks
Both the platform capability symbol and driver symbol must be set for the object to build. Users may enable Intel TDX guest support without the misc driver if `TDX_GUEST_DRIVER` is disabled.

## Test/Build Signals
Config tests should verify symbol selection of `TSM_REPORTS` and `TSM_MEASUREMENTS`, and module output with `CONFIG_TDX_GUEST_DRIVER=m`.

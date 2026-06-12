# Research: sources/linux/drivers/bus/mhi/Kconfig

## Purpose
Acts as the top-level Kconfig aggregator for the MHI bus subsystem by sourcing the host and endpoint submenus.

## Important APIs/data structures
- `source "drivers/bus/mhi/host/Kconfig"`
- `source "drivers/bus/mhi/ep/Kconfig"`

## Control flow
- Kconfig evaluation enters this file when the kernel configuration menu reaches the MHI bus area.
- It delegates all actual symbol definitions to the host and endpoint Kconfig files.

## Dependencies
- Kconfig parser infrastructure.
- The sourced host and endpoint Kconfig fragments.

## Integration points
- Provides the common entry point that makes both MHI host and MHI endpoint options visible in kernel configuration.

## Risks
- Minimal; its only failure mode is path drift if the sourced files move or rename.

## Test/build signals
- Build/config signal is whether host and endpoint MHI menu options appear correctly in `menuconfig` or other Kconfig frontends.
- No runtime behavior exists in this file.

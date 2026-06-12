# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_isr.h

## Purpose
- Declares the Nitrox interrupt registration APIs and provides a configuration-dependent stub for SR-IOV configuration.

## Important APIs/Data Structures
- Exports PF-mode interrupt registration/unregistration and SR-IOV interrupt registration/unregistration.
- Under `CONFIG_PCI_IOV`, declares `nitrox_sriov_configure()`, otherwise provides an inline stub returning 0.

## Control Flow
- Compile-time interface selection only; no runtime logic besides the stub return value in non-SR-IOV builds.

## Dependencies
- Includes `nitrox_dev.h`.

## Integration Points
- Implemented by `nitrox_isr.c` and consumed by Nitrox lifecycle code outside this subset.
- The stub design lets higher-level code call `nitrox_sriov_configure()` without additional `#ifdef`s.

## Risks
- The stub returning success in non-SR-IOV builds can mask the absence of real SR-IOV support if callers do not separately check configuration.

## Test/Build Signals
- Build signal: code should compile in both `CONFIG_PCI_IOV=y` and disabled configurations.
- Runtime signal: only the configured implementation has real effect; the stub is intentionally inert.

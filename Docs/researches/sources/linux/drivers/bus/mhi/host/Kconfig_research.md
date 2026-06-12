# Research: sources/linux/drivers/bus/mhi/host/Kconfig

## Purpose
Defines the kernel configuration symbols for the MHI host stack, optional debugfs support, and the generic PCI controller driver.

## Important APIs/data structures
- `config MHI_BUS`
- `config MHI_BUS_DEBUG`
- `config MHI_BUS_PCI_GENERIC`
- Help text documenting bus purpose, debugfs support, and generic PCI controller support.

## Control flow
- Selecting `MHI_BUS` enables the host-side MHI transport stack.
- `MHI_BUS_DEBUG` is gated by `DEBUG_FS` and adds host debugfs code.
- `MHI_BUS_PCI_GENERIC` depends on both `MHI_BUS` and `PCI` and enables the generic PCI controller driver.

## Dependencies
- Kconfig infrastructure and symbol dependency evaluation.

## Integration points
- Directly drives object selection in `drivers/bus/mhi/host/Makefile`.

## Risks
- Low; issues are mostly symbol/dependency drift between Kconfig and Makefiles or documentation mismatches.

## Test/build signals
- Build/config signal is the expected appearance and dependency gating of MHI host options in Kconfig frontends.
- No runtime behavior exists in this file.

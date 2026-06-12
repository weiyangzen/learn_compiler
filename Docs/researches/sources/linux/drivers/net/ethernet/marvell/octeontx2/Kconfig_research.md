# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/Kconfig

## Purpose
Defines Kconfig options for Marvell OcteonTX2 RVU networking support: mailbox support, Admin Function, PF, VF, dynamic caching control, and RVU E-Switch.

## Important APIs/Data Structures
- `OCTEONTX2_MBOX` is a hidden tristate selected by AF/PF drivers.
- `OCTEONTX2_AF` enables the RVU Admin Function driver and selects mailbox and devlink support.
- `NDC_DIS_DYNAMIC_CACHING` optionally disables dynamic NDC caching and locks down selected NIX/NPA contexts.
- `OCTEONTX2_PF` enables the NIC PF driver, selects mailbox/devlink/page-pool/DIM support, and conditionally selects AES crypto for MACsec.
- `OCTEONTX2_VF` enables the NIC VF driver and depends on PF support.
- `RVU_ESWITCH` enables RVU internal SR-IOV packet steering/switching support.

## Control Flow
Kconfig controls which object files are compiled by the Makefiles. Selecting AF or PF also selects mailbox code so common mailbox support is available before dependent drivers build.

## Dependencies
The AF and PF drivers require PCI, optional PTP clock support, and either ARM64 or 64-bit compile testing. PF also depends on MACsec compatibility and selects page-pool/DIM helper libraries.

## Integration Points
These symbols are consumed by `octeontx2/Makefile`, `octeontx2/af/Makefile`, and NIC Makefiles to assemble the relevant modules. They also shape feature availability for CN20K AF files included in the AF object list.

## Risks
- `OCTEONTX2_VF` depends on `OCTEONTX2_PF`, so building only VF support is not allowed through this Kconfig.
- Hidden mailbox support must stay selected by all users that need `rvu_mbox.o`.
- E-Switch defaults to module when PF is enabled, which may surprise minimal configurations.

## Test/Build Signals
Signals are `make olddefconfig`/menuconfig resolution, successful builds for `OCTEONTX2_AF=m/y`, `OCTEONTX2_PF=m/y`, and compile-test coverage on 64-bit platforms.

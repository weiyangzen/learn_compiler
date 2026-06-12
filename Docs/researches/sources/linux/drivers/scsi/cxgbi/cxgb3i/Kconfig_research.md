# Research: sources/linux/drivers/scsi/cxgbi/cxgb3i/Kconfig

## Purpose
This Kconfig file defines the `SCSI_CXGB3_ISCSI` tristate option for Chelsio T3 iSCSI offload support.

## Important APIs/Data Structures
- Symbol: `CONFIG_SCSI_CXGB3_ISCSI`.
- Prompt: `Chelsio T3 iSCSI support`.
- Dependencies: `PCI && INET`.
- Selected symbols: `NETDEVICES`, `ETHERNET`, `NET_VENDOR_CHELSIO`, `CHELSIO_T3`, `CHELSIO_LIB`, and `SCSI_ISCSI_ATTRS`.

## Control Flow
When the user enables this tristate, Kconfig pulls in the Chelsio T3 Ethernet/offload support and iSCSI transport attributes needed by `cxgb3i`. The build system then compiles the shared `cxgbi` library and the `cxgb3i` subdriver.

## Dependencies
- Requires PCI and IPv4/INET networking support.
- Selects the lower-level Chelsio T3 network driver and shared Chelsio library.
- Selects SCSI iSCSI transport attribute support for integration with the Linux iSCSI stack.

## Integration Points
- Drives `sources/linux/drivers/scsi/cxgbi/Makefile` and `cxgb3i/Kbuild` object selection.
- Makes the T3 iSCSI offload transport available as a kernel built-in or module depending on tristate choice.

## Risks
- Uses `select`, so it can force lower-level Chelsio symbols on without exposing all of their own optional constraints in this file.
- No explicit dependency on SCSI appears in this file; it relies on placement under the SCSI configuration tree and selected iSCSI attrs.

## Test/Build Signals
- Kconfig should allow `m` or `y` when PCI and INET are enabled.
- A configured build should include the T3 Ethernet support, Chelsio library, SCSI iSCSI attributes, `libcxgbi`, and `cxgb3i`.

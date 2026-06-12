# Research: sources/linux/drivers/scsi/cxgbi/cxgb4i/Kconfig

## Purpose
This Kconfig file defines the `SCSI_CXGB4_ISCSI` tristate option for Chelsio T4 iSCSI offload support.

## Important APIs/Data Structures
- Symbol: `CONFIG_SCSI_CXGB4_ISCSI`.
- Prompt: `Chelsio T4 iSCSI support`.
- Dependencies: `PCI && INET`, `PTP_1588_CLOCK_OPTIONAL`, `THERMAL || !THERMAL`, `ETHERNET`, and `TLS || TLS=n`.
- Selected symbols: `NET_VENDOR_CHELSIO`, `CHELSIO_T4`, `CHELSIO_LIB`, and `SCSI_ISCSI_ATTRS`.

## Control Flow
When enabled, Kconfig ensures the required networking, Chelsio T4, shared Chelsio library, and SCSI iSCSI attribute support are selected or present. Kbuild then includes the shared `cxgbi` library and descends into `cxgb4i/` to build the hardware-specific object.

## Dependencies
- Requires PCI, INET, Ethernet, optional PTP clock compatibility, thermal compatibility, and TLS either enabled compatibly or disabled.
- Selects the Chelsio T4 network driver and shared Chelsio support library.
- Selects Linux iSCSI transport attributes for SCSI integration.

## Integration Points
- Drives object selection in `sources/linux/drivers/scsi/cxgbi/Makefile` and `cxgb4i/Kbuild`.
- Coordinates with broader Chelsio T4 networking support that may also provide TLS, PTP, and thermal hooks.

## Risks
- Complex dependency clauses can make the symbol disappear from configuration menus depending on unrelated TLS, thermal, or PTP choices.
- Like the T3 option, it uses `select` for lower-level symbols, so maintainers must ensure selected drivers remain safe to force-enable under these dependencies.

## Test/Build Signals
- Kconfig visibility should be checked under combinations of TLS enabled/disabled, thermal enabled/disabled, and PTP optional settings.
- A configured T4 build should compile shared `libcxgbi.o` and `cxgb4i.o` and provide SCSI iSCSI transport attributes.

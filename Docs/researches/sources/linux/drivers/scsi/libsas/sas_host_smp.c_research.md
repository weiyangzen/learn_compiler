# Research: sources/linux/drivers/scsi/libsas/sas_host_smp.c

## Purpose

`sas_host_smp.c` implements a virtual SMP target for the SAS host itself. It answers selected SMP requests sent to the host through BSG, exposing host PHY information, manufacturer-like identity, SATA FIS reporting, GPIO writes, and PHY control operations without requiring a real expander rphy.

## Important APIs/Data Structures

- SMP response helpers: `sas_host_smp_discover()`, `sas_report_phy_sata()`, `sas_phy_control()`, and `sas_host_smp_write_gpio()`.
- GPIO bit helper: `try_test_sas_gpio_gp_bit()` exports a utility for interpreting SFF-8485 general-purpose GPIO bit ordering.
- Main entry point: `sas_smp_host_handler()` decodes the incoming SMP request and writes the response payload for host-level handling.
- State comes from `struct sas_ha_struct`, `struct asd_sas_phy`, transport `struct sas_phy`, attached `struct sas_rphy`, host template name, and low-level driver callbacks in `struct sas_internal`.

## Control Flow

`sas_smp_host_handler()` validates minimum request/reply sizes, copies the request scatterlist into a linear buffer, allocates a response buffer at least large enough for supported frames, verifies the request frame type, initializes a default unknown-function SMP response, and switches on the SMP function code.

Supported requests include REPORT GENERAL, REPORT MANUFACTURER INFORMATION, DISCOVER, REPORT PHY SATA, WRITE GPIO REGISTER, and PHY CONTROL. DISCOVER populates linkrate, SAS address, attached address, attached device type, and protocol fields for a host PHY. REPORT PHY SATA returns attached SATA identity and a byte-swapped device-to-host FIS when available. PHY CONTROL validates the operation, optionally routes SATA link reset through libata EH via `sas_try_ata_reset()`, otherwise calls the low-level driver's `lldd_control_phy()`.

WRITE GPIO REGISTER delegates to the optional low-level `lldd_write_gpio()` callback and maps callback failures to SMP function results. Unsupported or unimplemented SMP functions keep the default unknown response. The completed response is copied back to the reply scatterlist and `bsg_job_done()` completes the job with the selected response length.

## Dependencies

The file depends on BSG job payload scatterlists, SCSI host and transport SAS structures, libsas internals, GPIO bit layout conventions from SFF-8485/SFF-8489 comments, and low-level SAS driver callbacks for GPIO and PHY control. SATA reset filtering depends on libsas/libata integration through `sas_try_ata_reset()`.

## Integration Points

- `sas_expander.c` delegates SMP BSG requests with no remote PHY to `sas_smp_host_handler()`.
- Userspace SMP tools can inspect and control host PHYs through the SCSI BSG interface.
- Low-level SAS drivers provide optional GPIO write and required PHY control behavior.
- libata may handle SATA link reset requests when the targeted PHY is associated with a SATA device.

## Risks

- Request and reply length checks must match the SMP function frame sizes; copying beyond supplied payloads would corrupt memory.
- Host PHY arrays and `port->port_dev` pointers can be absent for disconnected PHYs, so handlers must return valid SMP result codes without dereferencing missing objects.
- PHY CONTROL exposes disruptive operations such as reset and disable; low-level callback failures must be surfaced accurately.
- GPIO bit indexing is non-obvious because register bytes are ordered per SFF-8485; off-by-one mistakes can address the wrong LED/GPIO bit.
- The source snapshot shows duplicated assignment text around PHY control failure handling in the displayed code path, so this area deserves compile/test attention.

## Test/Build Signals

- Requires `CONFIG_SCSI_SAS_HOST_SMP`; disabling it should omit this file from `libsas.o`.
- Build success validates BSG, SCSI transport SAS, and libsas callback declarations.
- Runtime tests should issue SMP REPORT GENERAL, DISCOVER, REPORT PHY SATA, WRITE GPIO with and without low-level support, and PHY CONTROL through BSG.
- Expected signals are correct SMP response codes for invalid PHY IDs, unknown functions, unsupported GPIO, SATA reset filtering, and low-level PHY control failures.

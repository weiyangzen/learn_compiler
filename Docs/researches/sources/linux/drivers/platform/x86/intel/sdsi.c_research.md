# Research: sources/linux/drivers/platform/x86/intel/sdsi.c

## Purpose
Implements the Intel On Demand / Software Defined Silicon auxiliary driver, exposing SDSi registers, certificates, metering data, and provisioning mailbox writes through sysfs binary attributes.

## Important APIs/Data Structures
`struct sdsi_priv` stores mailbox lock, control/mailbox/register MMIO pointers, GUID-derived layout sizes, and feature bits. `struct sdsi_mbox_info` describes command payloads and read buffers. `struct disc_table` mirrors the VSEC discovery entry. Bin attributes include `registers`, `state_certificate`, `meter_certificate`, `meter_current`, `provision_akc`, and `provision_cap`.

## Control Flow
Probe maps the discovery table, reads the GUID, selects v1/v2 layout sizes, maps the control/mailbox/register region via local or BAR-relative addressing, and reads enabled features. Reads acquire the mailbox, send a command qword, poll packets until end-of-message, copy data, and complete each transaction. Writes reject offset writes, check the in-band lock, build a qword-aligned payload with the command at the end, acquire the mailbox, and send a write transaction.

## Dependencies
Uses auxiliary bus, Intel VSEC, PCI resources, MMIO `readq`/`writeq`, `readq_poll_timeout`, mutexes, sysfs bin attributes, bitfield helpers, and overflow-safe sizing.

## Integration Points
Matches `intel_vsec.sdsi`. Sysfs visibility is gated by BIOS feature bits: registers are always readable, On Demand files need `SDSI_FEATURE_SDSI`, and metering files also need `SDSI_FEATURE_METERING`.

## Risks
Mailbox ownership can be busy for seconds after recent access. Protocol validation guards packet sizes and packet count but firmware status drives final errors. Provisioning writes are sensitive, root/admin sysfs operations and are blocked only by the in-band lock and feature visibility.

## Test/Build Signals
Build requires Intel VSEC and auxiliary bus support. Runtime signals include `guid`, binary sysfs files, `Invalid packet size`, `Packet size too large`, `Exceeded read attempts`, unrecognized GUID/access type, and mailbox timeout or busy errors.

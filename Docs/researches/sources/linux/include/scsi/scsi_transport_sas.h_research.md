# Research: sources/linux/include/scsi/scsi_transport_sas.h

## Purpose
`scsi_transport_sas.h` defines the SAS transport class objects and callbacks used to expose SAS phys, ports, remote phys, end devices, expanders, link rates, TLR, SMP BSG, and host removal behavior through the SCSI transport framework.

## Important APIs/Data Structures
- `enum sas_linkrate` enumerates physical and virtual link states and negotiated speeds.
- `struct sas_identify` stores device type, initiator/target protocols, SAS address, and phy identifier.
- `struct sas_phy` exposes local phy identity, link rates, error counters, port linkage, and LLDD hostdata.
- `struct sas_rphy`, `struct sas_end_device`, and `struct sas_expander_device` represent remote PHYs, end devices, and expanders.
- `struct sas_port` groups phys and optionally links to an rphy.
- `struct sas_function_template` defines transport callbacks for link errors, enclosure/bay IDs, phy reset/enable/setup/release, speed setting, and SMP handling.
- APIs allocate/add/delete/free phys, ports, rphys, attach/release transport, remove hosts/children, and control TLR.

## Control Flow
Drivers attach a SAS transport template, allocate local phys and ports, add them to the device model, and create rphys/end-devices/expanders as discovery identifies attached devices. Transport callbacks service sysfs operations such as phy reset, enable, speed changes, link-error reads, and SMP BSG requests.

## Dependencies
The header depends on Linux transport class, mutexes, BSG, types, and SAS protocol definitions from `sas.h`.

## Integration Points
It is the sysfs/device-model counterpart to `libsas.h`. Libsas and SAS LLDDs use these objects to expose topology to userspace and map SCSI targets back to SAS rphys. It also exposes ATA NCQ priority support checks for SAS-attached ATA devices.

## Risks
Device lifetimes across phys, ports, rphys, and SCSI targets must be carefully balanced. Linkrate values include virtual states that are not wire values. SMP handlers run through BSG and must validate request/response buffers. TLR capability flags affect command retry behavior.

## Test/Build Signals
Build signals include SAS transport class and libsas drivers. Runtime signals include sysfs phy/port/rphy creation, link error reporting, phy reset/enable, SMP BSG operations, rphy add/remove/delete, host removal, TLR enable/disable, and SAS address lookup from SCSI devices.

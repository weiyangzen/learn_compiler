# Research: sources/linux/arch/s390/net/pnet.c

## Purpose
Extracts physical network identifiers (PNETIDs) from supported s390 network devices so software can infer whether ports share the same physical network domain.

## Important APIs/Data Structures
- Internal `pnet_ids_by_device()`: reads and decodes up to 64 bytes of utility-string data from a device.
- Exported API `pnet_id_by_dev_port(struct device *dev, unsigned short port, u8 *pnetid)`.
- Constants define 16-byte IDs across up to four ports.
- Device-type handling covers `ccwgroup` devices and s390 PCI devices (`struct zpci_dev`).

## Control Flow
The exported helper validates the device and port index, fetches the raw utility string via `pnet_ids_by_device()`, converts EBCDIC to ASCII, and returns the 16-byte slice for the requested port if it is nonzero. Unsupported device types or empty IDs return `-ENOENT`/`-EOPNOTSUPP`.

## Dependencies
- Generic device model plus s390 ccwgroup/ccwdev and PCI (`zpci_dev`) support.
- EBCDIC conversion helpers.

## Integration Points
- Exported as `EXPORT_SYMBOL_GPL(pnet_id_by_dev_port)` for drivers or topology code that need network-domain hints.
- Reuses the same `util_str` field that the s390 PCI subsystem populates for devices.

## Risks
- Utility-string interpretation is device-type specific; extending support to new device classes requires care.
- The API returns raw fixed-width identifiers rather than NUL-terminated strings, so callers must treat the result as binary/text hybrid data.

## Test/Build Signals
- Built only with `CONFIG_HAVE_PNETID`.
- Module metadata identifies it as a standalone helper component.
- Runtime validation is straightforward: supported devices should expose nonzero PNETID slices per port.

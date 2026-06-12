# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pcie.h

## Purpose
`pcie.h` is the minimal public header for the PCIe brcmfmac bus backend. It exposes the bus-private object used by common bus/core code without leaking the implementation-heavy PCIe state held in `pcie.c`.

## Important APIs/Data Structures
- `struct brcmf_pciedev` contains a `struct brcmf_bus *bus` and an opaque `struct brcmf_pciedev_info *devinfo`.
- `struct brcmf_pciedev_info` is only forward-referenced here; its full definition stays private to `pcie.c`.

## Control Flow
The header has no executable control flow. During PCIe probe, `pcie.c` allocates a `struct brcmf_pciedev`, stores it in `bus->bus_priv.pcie`, and fills its `bus` and `devinfo` links. Common code can carry the wrapper through `brcmf_bus` while PCIe internals remain private.

## Dependencies
The file depends on prior declarations of `struct brcmf_bus` and the private `struct brcmf_pciedev_info`; it intentionally includes no other headers.

## Integration Points
- Included by `pcie.c` to define the bus-private wrapper.
- Referenced indirectly through `struct brcmf_bus::bus_priv.pcie` by the broader brcmfmac bus framework.

## Risks
The main risk is ownership/lifetime: `bus` and `devinfo` are cross-linked and freed during PCIe remove/failure paths. Because the private details are opaque, any new external user would need additional accessors rather than dereferencing implementation state.

## Test/Build Signals
Compilation verifies the wrapper type is available to `pcie.c` and common bus-private storage. There are no standalone runtime tests for this header.

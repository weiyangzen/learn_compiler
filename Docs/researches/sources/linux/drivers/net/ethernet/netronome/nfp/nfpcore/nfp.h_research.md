# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp.h

## Purpose
Declares core NFP device query/access APIs for hardware info, NSP low-level configuration access, and resource-table management. It also defines resource names used to acquire firmware-owned address ranges.

## Important APIs/Data Structures
- Hardware info APIs: `nfp_hwinfo_read()`, `nfp_hwinfo_lookup()`, `nfp_hwinfo_get_packed_strings()`, and `nfp_hwinfo_get_packed_str_size()`.
- NSP APIs expose CPP access, modified/config state tracking, ETH table read/write, identify reads, and sensor reads.
- Resource names include vNIC PCI resources, hardware info, service processor, diagnostic, NFFW table, and MAC statistics.
- Resource APIs include table init, acquire/release/wait, and accessors for CPP ID, name, address, and size.

## Control Flow
This header is declarative. Callers initialize the resource table, wait for or acquire named resources, use accessors to map/read them, and release handles when done. NSP callers use the state object to read or write service-processor-managed configuration.

## Dependencies
Includes Linux device/types headers and `nfp_cpp.h` for CPP access types.

## Integration Points
Debug dump code uses hardware-info lookup and packed strings. PF/VF/app code uses NSP ETH tables and resource mappings indirectly through NFP core helpers. Resource constants identify firmware regions used by vNIC, hardware info, NSP, NFFW, and MAC statistics paths.

## Risks
Resource names are firmware ABI strings and comments note CRC32-POSIX keying. Incorrect names or missing release calls can prevent resource acquisition or leak locks. NSP config modified state must be kept coherent around writes.

## Test/Build Signals
Build signals include implementations matching all declarations. Runtime signals include successful hardware-info reads, ETH table refresh, resource table initialization, named resource acquisition/release, and debug dump hardware-info TLVs resolving values.

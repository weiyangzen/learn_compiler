# Research: sources/linux/include/uapi/linux/if_macsec.h

## Purpose
Defines the generic-netlink control ABI for MACsec secure channels, secure associations, keys, cipher IDs, offload selection, commands, and statistics.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_MACSEC_H`, 14 object-like macros, 0 function-like macros, 0 named struct/union declarations, 10 enum declarations. Named structures/unions: none. Enum namespaces: `macsec_attrs`, `macsec_secy_attrs`, `macsec_rxsc_attrs`, `macsec_sa_attrs`, `macsec_offload_attrs`, `macsec_nl_commands`, `macsec_rxsc_stats_attr`, `macsec_sa_stats_attr`, `macsec_txsc_stats_attr`, `macsec_secy_stats_attr`. Function-like helper macros: none. Dominant constant families: `MACSEC_CIPHER` (4), `MACSEC_GENL` (2), `MACSEC_MAX` (2), `MACSEC_DEFAULT` (2), `MACSEC_KEYID` (1), `MACSEC_SALT` (1), `MACSEC_MIN` (1), `MACSEC_STD` (1).

Representative constants and aliases:
- `MACSEC_GENL_NAME` = `"macsec"`
- `MACSEC_GENL_VERSION` = `1`
- `MACSEC_MAX_KEY_LEN` = `128`
- `MACSEC_KEYID_LEN` = `16`
- `MACSEC_SALT_LEN` = `12`
- `MACSEC_CIPHER_ID_GCM_AES_128` = `0x0080C20001000001ULL`
- `MACSEC_CIPHER_ID_GCM_AES_256` = `0x0080C20001000002ULL`
- `MACSEC_CIPHER_ID_GCM_AES_XPN_128` = `0x0080C20001000003ULL`
- `MACSEC_CIPHER_ID_GCM_AES_XPN_256` = `0x0080C20001000004ULL`
- `MACSEC_DEFAULT_CIPHER_ID` = `0x0080020001000001ULL`
- `MACSEC_DEFAULT_CIPHER_ALT` = `MACSEC_CIPHER_ID_GCM_AES_128`
- `MACSEC_MIN_ICV_LEN` = `8`
- `MACSEC_MAX_ICV_LEN` = `32`
- `MACSEC_STD_ICV_LEN` = `16`

## Control Flow
User space sends MACSEC_CMD_* requests under MACSEC_GENL_NAME with MACSEC_ATTR_* roots and nested SecY/RXSC/SA/offload/stat attributes; the kernel validates those attributes before changing MACsec state.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
macsec netdevice configuration tools, generic netlink family registration, MACsec software datapath, and hardware offload drivers depend on this contract.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Key material, key IDs, salt length, cipher IDs, packet number width, and offload state are security-sensitive; incorrect attribute packing can create incompatible or unsafe configuration.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
Generic-netlink policy tests, MACsec selftests, iproute2 macsec commands, and builds against linux/types.h expose most ABI breakage. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.

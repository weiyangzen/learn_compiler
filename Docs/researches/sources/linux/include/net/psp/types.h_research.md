# Research: sources/linux/include/net/psp/types.h

## Purpose
Defines PSP wire header, device configuration/state, capabilities, SKB extension, key material, association state, stats, and driver callback operations.

## Important APIs/Data Structures
`struct psphdr`, `struct psp_dev_config`, `struct psp_dev`, `struct psp_dev_caps`, `struct psp_skb_ext`, `struct psp_key_parsed`, `struct psp_assoc`, `struct psp_dev_stats`, and `struct psp_dev_ops`.

Source inventory: 15 structs, 0 enums, 0 callback typedefs, 15 macros, and 0 function declarations or inline helpers. Representative structs: `netlink_ext_ack`, `psphdr`, `psp_dev_config`, `psp_dev`, `net_device`, `psp_dev_ops`, `psp_dev_caps`, `mutex`, plus 7 more. Representative enums: none found in this header. Representative macros: `PSP_DEFAULT_UDP_PORT`, `PSP_ENCAP_HLEN`, `PSP_SPI_KEY_ID`, `PSP_SPI_KEY_PHASE`, `PSPHDR_CRYPT_OFFSET`, `PSPHDR_VERFL_SAMPLE`, `PSPHDR_VERFL_DROP`, `PSPHDR_VERFL_VERSION`, `PSPHDR_VERFL_VIRT`, `PSPHDR_VERFL_ONE`, plus 5 more. Representative functions/helpers: none found in this header.

## Control Flow
PSP devices advertise capabilities, accept configuration and key rotation callbacks, allocate receive SPI/key pairs, install transmit associations, maintain active/previous/stale association lists, and report core/device stats.

## Dependencies
The header includes `<linux/mutex.h>`, `<linux/refcount.h>`. Its include guard is `__NET_PSP_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Used by PSP core functions, netdevice drivers exposing PSP support, socket association code, UDP PSP encapsulation, and netlink extack configuration paths.

## Risks
Key length, SPI bit fields, generation validity, flexible driver-private association storage, and stats initialization are security- and ABI-sensitive.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/psp/types.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.

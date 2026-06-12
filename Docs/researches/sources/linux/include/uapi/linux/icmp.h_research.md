# Research: sources/linux/include/uapi/linux/icmp.h

## Purpose
This header defines IPv4 ICMP UAPI packet layouts, message type/code constants, filter structures, and extended echo/extension header records.

## Important APIs and Data Structures
Constants cover ICMP echo, unreachable, redirect, time-exceeded, parameter-problem, timestamp, address-mask, and extended echo messages with their code values. `struct icmphdr` describes the base ICMP header union. `struct icmp_filter` supports socket filtering. Extension structs include `icmp_ext_hdr`, `icmp_extobj_hdr`, `icmp_ext_echo_ctype3_hdr`, and `icmp_ext_echo_iio`.

## Control Flow
Packet parsers read `struct icmphdr`, branch on type/code, then interpret the relevant union member or extension payload. Socket users can set `ICMP_FILTER` to block selected message types.

## Dependencies
It includes `<linux/types.h>`, `<asm/byteorder.h>`, `<linux/if.h>`, and `<linux/in6.h>`.

## Integration Points
It integrates with raw ICMP sockets, ping/traceroute-style tools, network stack protocol handling, and extended echo interface identification.

## Risks
The header uses endian-sensitive bitfields for gateway/address and extension fields. Consumers must validate packet length before reading extension objects and must treat deprecated message types carefully.

## Test and Build Signals
Build signals include network tools compiling against the packet structs. Runtime signals include correct echo request/reply parsing, unreachable/code handling, socket filter behavior, checksum-valid packets, and safe parsing of extension headers.

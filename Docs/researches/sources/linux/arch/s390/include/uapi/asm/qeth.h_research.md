# Research: sources/linux/arch/s390/include/uapi/asm/qeth.h

## Purpose
Declares the ioctl-facing ABI used by the s390 `qeth` network driver for ARP cache management, SNMP control, card type queries, and OAT queries.

## Important APIs/data structures
The `SIOC_QETH_*` constants define the ioctl command numbers. `struct qeth_arp_cache_entry` models a basic MAC/IP cache element. The `qeth_arp_qi_entry*` family represents query results with IPv4/IPv6 and long/short variants. `struct qeth_arp_query_user_data` is the central in/out buffer descriptor, and `struct qeth_query_oat_data` carries OAT request metadata.

## Control flow
Userspace fills `qeth_arp_query_user_data`, sets mask bits such as `QETH_QARP_STRIP_ENTRIES` and `QETH_QARP_WITH_IPV6`, and passes a pointer to storage where the driver writes packed entry arrays. The union in `qeth_arp_query_user_data` switches meaning from requested buffer size on input to entry count on output.

## Dependencies
Depends on `linux/types.h` and `linux/ioctl.h`. Its practical dependency is the `qeth` driver implementation that interprets the ioctl-private command range.

## Integration points
Consumed by s390 networking tools that manage ARP state or query adapter-specific information. The layout is tightly coupled to driver-private formatting rather than generic netlink or ethtool interfaces.

## Risks
Packed structs and raw userspace pointers make alignment and buffer sizing important. The fixed `QETH_QARP_USER_DATA_SIZE` and multiple result record variants mean user tooling must understand which record flavor the driver returned.

## Test/build signals
Build signal is header compatibility with networking utilities. Runtime signal is successful ioctl exchange with qeth hardware, especially mixed IPv4/IPv6 ARP query handling and buffer-length edge cases.

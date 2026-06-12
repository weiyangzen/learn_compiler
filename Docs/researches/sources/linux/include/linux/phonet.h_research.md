# Research: sources/linux/include/linux/phonet.h

## Purpose
`phonet.h` defines the kernel-facing interface for Phonet socket network-device ioctls. It bridges internal kernel users with the UAPI Phonet definitions.

## Important APIs/Data Structures
- `SIOCPNGAUTOCONF` defines a private device ioctl for Phonet auto-configuration.
- `struct if_phonet_autoconf` contains the Phonet device identifier.
- `struct if_phonet_req` carries a fixed interface name and a union currently containing `ifr_phonet_autoconf`.
- The convenience macro `ifr_phonet_autoconf` aliases the union member.

## Control Flow
There is no executable control flow. Callers allocate or receive `struct if_phonet_req`, fill the requested union field, and route it through netdevice ioctl handling.

## Dependencies
The file depends on `uapi/linux/phonet.h` for public Phonet constants and types, and uses socket ioctl numbering through the UAPI include chain.

## Integration Points
It integrates with network device ioctl handlers and Phonet socket support. The fixed `ifr_phonet_name[16]` mirrors common interface-name sizing conventions used by netdevice request structs.

## Risks
Risks are ABI shape and bounds: the structure layout, private ioctl number, and fixed name buffer must match the handlers that copy data from userspace. Adding fields to the union requires preserving compatibility.

## Test/Build Signals
Builds with Phonet enabled should compile ioctl users and handlers. Runtime signals would be successful Phonet interface auto-configuration paths and ioctl error handling for invalid device identifiers.

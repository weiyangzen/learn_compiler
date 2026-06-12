# Research: sources/linux/include/linux/if_phonet.h

## Purpose
This small header provides kernel-side Phonet network interface declarations while importing the Phonet UAPI definitions.

## Important APIs/Data Structures
The only kernel symbol declared is `phonet_header_ops`, a `struct header_ops` instance used by Phonet netdevices for link-layer header operations. UAPI Phonet constants and structures are included from `uapi/linux/if_phonet.h`.

## Control Flow
There is no inline control flow. Netdevice setup code references the exported header operations table when configuring a Phonet interface.

## Dependencies
It depends on the Phonet UAPI header and assumes `struct header_ops` is visible to translation units that include or use the declaration through netdevice context.

## Integration Points
Phonet device registration and packet header construction/parsing use `phonet_header_ops` to connect protocol-specific L2 behavior to generic netdevice code.

## Risks
The declaration is minimal; misuse mainly comes from assigning the header operations to incompatible devices or building code without the implementing object.

## Test/Build Signals
Compile/link coverage of Phonet support is the main signal. Runtime validation is packet transmission/reception through Phonet interfaces with correct header operations.

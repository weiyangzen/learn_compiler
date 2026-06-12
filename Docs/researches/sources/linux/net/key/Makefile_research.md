# Research: sources/linux/net/key/Makefile

## Purpose
Builds the PF_KEY key-management socket implementation when enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_NET_KEY) += af_key.o` selects the PF_KEY object based on `CONFIG_NET_KEY`.

## Control Flow
There is no runtime control flow in this file. Kbuild expands the object list from the configuration and links `af_key.o` built-in or as a module.

## Dependencies
Depends on `CONFIG_NET_KEY`, whose definition is outside this listed file set. The only directly visible dependency is the existence of `af_key.c` as the implementation object.

## Integration Points
Connects the net/key directory to the kernel build for PF_KEY support. PF_KEY is typically used by IPsec/XFRM key management, but this Makefile only expresses the object selection.

## Risks
The file is intentionally minimal. Risk is limited to object naming/config mismatch; if `CONFIG_NET_KEY` is enabled and `af_key.o` fails to build, the issue is in the implementation or its config dependencies, not this Makefile.

## Test/Build Signals
Build signal is a configuration with `CONFIG_NET_KEY=m/y` producing `af_key.o`/module linkage, and disabled configurations omitting it.

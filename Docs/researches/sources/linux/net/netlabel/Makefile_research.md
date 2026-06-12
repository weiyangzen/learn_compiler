# Research: sources/linux/net/netlabel/Makefile

## Purpose
`netlabel/Makefile` defines which NetLabel source objects are built when the NetLabel subsystem is enabled.

## Important APIs/data structures
This is kbuild metadata. Its important data is the `obj-y` object list for NetLabel core components, including address-list support and other subsystem files.

## Control flow
There is no runtime control flow. Kbuild reads this Makefile, expands object lists based on configuration, and compiles/links the listed `.o` files into the networking build.

## Dependencies
Dependencies are kbuild, the Kconfig symbol that descends into this directory, and the listed NetLabel source files.

## Integration points
The Makefile integrates `netlabel_addrlist.o` with the rest of the NetLabel subsystem and ensures helpers are available to domain hash, mapping, and management code.

## Risks
Missing an object can produce link errors or silently drop functionality. Object ordering can matter if initialization sections or built-in link dependencies assume a sequence.

## Test/build signals
Signals are successful kbuild compilation with NetLabel enabled, no unresolved NetLabel symbols, and expected object inclusion in built-in or module outputs depending on the configuration.

# Research: sources/linux/net/dcb/Makefile

## Purpose
This Makefile defines the DCB subsystem objects built when the DCB directory participates in the kernel networking build.

## Important APIs/Data Structures
The only build rule is `obj-y += dcbnl.o dcbevent.o`, which links the rtnetlink DCB implementation and notifier-chain event implementation into the built-in networking object for this directory.

## Control Flow
Kbuild descends into the directory when selected by the parent build and adds `dcbnl.o` and `dcbevent.o` to the built-in object list. There is no module-specific rule or conditional object split in this file.

## Dependencies
The Makefile depends on Kbuild parent logic, normally controlled by DCB configuration, to decide whether the directory is visited. The object files themselves depend on networking, rtnetlink, netdevice, notifier, and DCB UAPI headers.

## Integration Points
`dcbnl.o` supplies RTM_GETDCB/RTM_SETDCB handlers and application table helpers. `dcbevent.o` supplies exported DCB notifier-chain APIs used by drivers or other networking code interested in DCB application events.

## Risks
The unconditional `obj-y` entries mean configuration gating must happen at a higher Makefile level. If the directory is entered unexpectedly, both files are built as built-in code rather than as loadable module pieces.

## Test/Build Signals
Build validation should check that enabling DCB includes both `dcbnl.o` and `dcbevent.o`, and that disabling the parent DCB option prevents this directory from contributing objects.

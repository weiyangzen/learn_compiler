# Research: sources/gcc/libobjc/objc-private/protocols.h

## Purpose
`objc-private/protocols.h` declares private protocol-subsystem entry points used during runtime bootstrap and protocol registration. It is the narrow interface that `init.c` uses to seed protocol lookup support.

## Important APIs/Data Structures
The header exposes `__objc_protocols_init(void)` and `__objc_protocols_add_protocol(const char *name, struct objc_protocol *object)`. It does not define protocol structures itself; those come from `objc-private/module-abi-8.h`.

## Control Flow
The header has no executable logic. Its semantics are that the runtime must first initialize its protocol tables and can then register protocols by name as modules are loaded.

## Dependencies
It depends on `struct objc_protocol` being known by the includer. The actual storage strategy is intentionally hidden behind the declared functions.

## Integration Points
`init.c` calls `__objc_protocols_init()` during first bootstrap and later calls `__objc_protocols_add_protocol()` when `__objc_init_protocol` installs or discovers protocol objects. Public protocol-facing APIs declared elsewhere ultimately rely on this private registration path.

## Risks
Because the file only exposes bootstrap hooks, the biggest risk is silent dependence on implementation details not documented here, such as required locking or duplicate-name handling. Any change in those behaviors must remain compatible with `init.c`'s assumptions.

## Test/Build Signals
Successful builds link these declarations to the protocol implementation. Runtime signals include protocol objects becoming discoverable by name after module load and deferred protocol lists in `init.c` draining correctly once `Protocol` is available.

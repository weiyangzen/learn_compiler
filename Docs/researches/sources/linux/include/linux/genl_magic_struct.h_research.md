# Research: sources/linux/include/linux/genl_magic_struct.h

## Purpose
This header supplies the schema-side macros for generated generic-netlink families. It validates required preprocessor definitions, defines DRBD-specific attribute flags, declares enums and message structs from the schema include file, and exposes register/unregister prototypes.

## Important APIs/Data Structures
Required definitions are `GENL_MAGIC_FAMILY`, `GENL_MAGIC_VERSION`, and `GENL_MAGIC_INCLUDE_FILE`. Public prototypes are `<family>_genl_register()` and `<family>_genl_unregister()`. Attribute flags include `DRBD_F_REQUIRED`, `DRBD_F_SENSITIVE`, and `DRBD_F_INVARIANT`. Field macros describe flags, integers, strings, and binary arrays. Generated outputs include operation enums, top-level attribute enums, nested attribute enums, compile-time uniqueness assertions, C structs, and signedness enums.

## Control Flow
The header repeatedly redefines `GENL_*`, `__field`, and `__array` macros, then includes the schema file to emit a specific product each pass. `switch`-case duplicate checking forces compile-time failures for duplicate operation or attribute numbers.

## Dependencies
It depends on `linux/args.h`, generic types, and `<net/genetlink.h>` for netlink constants and structs. `nla_put_u64_0pad()` wraps aligned 64-bit attribute emission.

## Integration Points
`genl_magic_func.h` builds on the structures and enums emitted here. Drivers or subsystems using this generator provide the descriptor include file and then compile generated netlink family support.

## Risks
Schema macros are global preprocessor machinery; include order and missing definitions are fatal. Attribute flags are DRBD-specific despite living in a generic-looking header. Defaults are syntactic markers and do not automatically initialize struct fields in this header.

## Test/Build Signals
Build should catch missing defines and duplicate enum values. Functional signals include generated struct layout, policy compatibility with generated parsers, signedness metadata, and register/unregister symbol names matching the configured family.

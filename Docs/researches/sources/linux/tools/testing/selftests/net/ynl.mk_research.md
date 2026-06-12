# Research: sources/linux/tools/testing/selftests/net/ynl.mk

## Purpose
`ynl.mk` is a selftests/net makefile snippet for programs that need YNL-generated netlink bindings and `libynl.a`. It centralizes include flags, generated-output dependencies, libynl rebuild triggers, and cleanup paths.

## Important APIs/Data Structures
Inputs are make variables `YNL_GENS`, `YNL_GEN_PROGS`, and `YNL_GEN_FILES`. Derived variables are `YNL_OUTPUTS`, `YNL_SPECS`, and `YNL_GENS_HASH`. It appends CFLAGS for generated outputs and defines a rule for `$(OUTPUT)/libynl.a`.

## Control Flow
Outputs that depend on YNL are made to depend on `$(OUTPUT)/libynl.a` and receive YNL include directories. The snippet computes a hash of `YNL_GENS` into a signature filename; changing the family list removes old signatures and creates a new one. `libynl.a` is rebuilt by invoking `make` under `tools/net/ynl` with `GENS="$(YNL_GENS)"`, then copied into `$(OUTPUT)`.

## Dependencies
Requires GNU make, `sha1sum`, kernel netlink YAML specs under `Documentation/netlink/specs`, the tools/net/ynl build system, and variables such as `OUTPUT`, `top_srcdir`, `KHDR_INCLUDES`, `Q`, and `MAKE` from the parent selftest make context.

## Integration Points
Used by selftests/net makefiles that build YNL-dependent test programs, such as tuntap/YNL rtnetlink helpers. It adds `EXTRA_CLEAN` entries for generated YNL objects, caches, signatures, and copied `libynl.a`.

## Risks
The rebuild trigger hashes only the family-list variable, not contents of generated source code beyond YAML prerequisites. It removes `tools/net/ynl/libynl.a` before rebuilding, affecting the shared source tree build artifact. Missing `sha1sum` or unset parent variables will break the rule.

## Test/Build Signals
Build success is `$(OUTPUT)/libynl.a` plus YNL-dependent programs/files compiling with generated headers. Cleanup should remove `.libynl-*.sig` and copied YNL archive through `EXTRA_CLEAN`.

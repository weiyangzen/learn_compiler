# Research: sources/linux/include/acpi/acconfig.h

## Purpose
`acconfig.h` centralizes ACPICA global configuration constants, fixed specification limits, default cache depths, and debugger buffer sizes. It provides build-time defaults that shape interpreter behavior, resource limits, table discovery, and compatibility with existing firmware.

## Important APIs/data structures
This header exports macros rather than data structures. Important constants include `ACPI_OS_NAME`, object cache depths such as `ACPI_MAX_STATE_CACHE_DEPTH`, validation switches such as `ACPI_CHECKSUM_ABORT`, reduced-hardware selection through `ACPI_REDUCED_HARDWARE`, interpreter limits such as `ACPI_MAX_SLEEP` and `ACPI_MAX_LOOP_TIMEOUT`, method and operand-stack sizes, RSDP search windows, serial bus buffer sizes, and UUID string/buffer lengths.

## Control flow
There is no runtime control flow here. The control effect is preprocessor-driven: downstream headers and C files compile constants directly into initialization, table scanning, interpreter stack sizing, AML loop timeout enforcement, and optional reduced-hardware stubs.

## Dependencies
The file assumes ACPICA boolean-style macros such as `TRUE` and `FALSE` are already available from environment/type headers. It is pulled into the public interface by `acpixf.h`, which uses these constants for globals like `acpi_gbl_max_loop_iterations`, debug defaults, and hardware-dependent interface gating.

## Integration points
ACPICA initialization, table management, namespace/interpreter caches, debugger code, and OS compatibility handling all consume these definitions. Linux builds inherit the defaults unless platform/environment headers override preprocessor symbols such as `ACPI_CHECKSUM_ABORT` or `ACPI_REDUCED_HARDWARE`.

## Risks
Changing constants can have broad effects. `ACPI_OS_NAME` affects firmware code paths that check `_OS`; cache depths and owner ID counts affect memory behavior; reduced-hardware settings remove hardware-facing interfaces; RSDP window constants affect early table discovery. The file mixes spec constants with tunable defaults, so edits must distinguish compatibility policy from actual ACPI limits.

## Test/build signals
Compile-time coverage is the primary signal because consumers depend on macros. Runtime signals include ACPI table discovery success, namespace initialization, AML execution without unexpected loop aborts, and absence of regressions in platforms that depend on Windows-compatible `_OS` behavior.

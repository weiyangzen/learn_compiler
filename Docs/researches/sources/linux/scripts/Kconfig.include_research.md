# Research: sources/linux/scripts/Kconfig.include

## Purpose
`Kconfig.include` supplies Kconfig-time helper macros for probing compiler, assembler, linker, userspace-link, and Rust compiler capabilities.

## Important APIs/data structures
It defines `if-success`, `success`, `failure`, `cc-option`, `ld-option`, `as-instr`, `as-instr64`, `cc_can_link_user`, `rustc-option`, version variables such as `cc-name`, `cc-version`, `as-name`, `as-version`, `ld-name`, `ld-version`, and bitness flags `m32-flag`/`m64-flag`.

## Control flow
Kconfig evaluation runs shell probes through `$(shell,...)`, errors if required tools are unavailable or unsupported, and records tool names/versions using companion scripts.

## Dependencies
It depends on `scripts/cc-version.sh`, `scripts/as-version.sh`, `scripts/ld-version.sh`, `scripts/cc-can-link.sh`, Rust version scripts, and configured tool variables like `CC`, `LD`, `RUSTC`, and `CLANG_FLAGS`.

## Integration points
Architecture and feature Kconfig files use these macros to gate options based on toolchain support.

## Risks
Probe commands execute during configuration, so slow or side-effect-prone tool wrappers can make Kconfig brittle. Unsupported or missing tool detection is intentionally fatal.

## Test/build signals
A successful configuration pass yields populated tool version variables and no `$(error-if,...)` failures.

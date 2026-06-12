# Research: sources/linux/tools/testing/selftests/net/ovpn/Makefile

## Purpose
This Makefile builds and packages the OpenVPN data-channel accelerator selftests. It compiles the generated helper binary `ovpn-cli` and declares the shell tests, JSON fixtures, peer files, key material, and YNL helper needed at runtime.

## Important APIs/Data Structures
Important build variables are `CFLAGS`, `VAR_CFLAGS`, `LDLIBS`, `TEST_FILES`, `TEST_PROGS`, and `TEST_GEN_FILES`. It uses pkg-config when available for `mbedcrypto-3`, `mbedtls-3`, `libnl-3.0`, and `libnl-genl-3.0`, with fallback include and linker flags.

## Control Flow
Make expands compile and link flags, enumerates runtime files and test programs, sets `TEST_GEN_FILES := ovpn-cli`, then includes `../../lib.mk` to inherit the kselftest build/install rules.

## Dependencies
The generated helper depends on kernel headers, libnl, libnl-genl, mbedTLS/mbedcrypto, and the local `ovpn-cli.c`. Runtime tests depend on `common.sh`, `data64.key`, peer files, JSON expected output, and the YNL CLI path listed in `TEST_FILES`.

## Integration Points
The file integrates this directory with kselftest by exposing `TEST_PROGS` for execution and `TEST_FILES` for installation. The shell wrappers all expect the built `ovpn-cli` in this directory unless `OVPN_CLI` overrides it.

## Risks
Host-library naming can vary, so pkg-config fallbacks may not match every distribution. Missing YNL files, key material, or JSON fixtures will make installed tests fail even if `ovpn-cli` builds.

## Test/Build Signals
A good build produces `ovpn-cli` with no compiler/linker errors and the kselftest install tree contains all listed `TEST_FILES` and `TEST_PROGS`.

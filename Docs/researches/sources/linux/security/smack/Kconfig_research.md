# Research: sources/linux/security/smack/Kconfig

## Purpose

`Kconfig` defines the build-time configuration choices for the Smack LSM, including the main module and optional bring-up, netfilter secmark, and append-signal behavior.

## Important APIs/Data Structures

- `SECURITY_SMACK` enables Simplified Mandatory Access Control Kernel Support and selects required networking security support.
- `SECURITY_SMACK_BRINGUP` enables reporting on accesses granted by rules carrying the bring-up mode.
- `SECURITY_SMACK_NETFILTER` enables packet marking using secmarks for netfilter.
- `SECURITY_SMACK_APPEND_SIGNALS` changes signal-delivery permission checks from write to append semantics.

## Control Flow

The main option depends on networking, INET, and the LSM framework, and selects NetLabel plus network security support. Optional symbols are visible only when Smack or relevant networking pieces are enabled. These symbols control conditional compilation in `smack.h`, `smack_access.c`, networking code, and the Smack Makefile.

## Dependencies

The file expresses dependencies on `NET`, `INET`, `SECURITY`, `NETWORK_SECMARK`, and `NETFILTER`, and selects `NETLABEL` and `SECURITY_NETWORK` for the core Smack option.

## Integration Points

`sources/linux/security/smack/Makefile` uses `CONFIG_SECURITY_SMACK` and `CONFIG_SECURITY_SMACK_NETFILTER` to build objects. `smack.h` uses these options to define IPv6 labeling behavior, bring-up constants, and signal permission mode. `smack_access.c` changes auditing and return codes when bring-up or append-signal options are active.

## Risks

Changing dependencies can produce invalid builds if Smack compiles without required networking or NetLabel support. The append-signal option changes policy semantics and can break existing rule sets if enabled unexpectedly. Bring-up mode intentionally permits broad rules while logging, so it should remain opt-in.

## Test/Build Signals

Build signals include all four symbols toggled in relevant combinations, especially with and without netfilter secmarks. Runtime signals include Smack enabled as an LSM, bring-up audit messages when configured, secmark packet labeling when netfilter mode is enabled, and signal delivery using append permissions when selected.

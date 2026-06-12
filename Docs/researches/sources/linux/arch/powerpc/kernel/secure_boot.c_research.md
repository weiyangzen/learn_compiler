# Research: sources/linux/arch/powerpc/kernel/secure_boot.c

## Purpose
This file exposes PowerPC firmware secure-boot and trusted-boot state to generic kernel consumers by reading Power firmware device-tree properties.

## Important APIs/Data Structures
- `get_ppc_fw_sb_node()`: searches for compatible secure-boot firmware nodes.
- `is_ppc_secureboot_enabled()`: returns whether OS secure-boot enforcement is active.
- `arch_get_secureboot()`: architecture hook used by generic secure-boot code.
- `is_ppc_trustedboot_enabled()`: reports trusted-boot status.

## Control Flow
- Each query first checks a modern secure-boot-compatible firmware node for boolean properties such as `os-secureboot-enforcing` or `trusted-enabled`.
- If that path is absent, the code falls back to legacy root-node integers `ibm,secure-boot` and `ibm,trusted-boot`.
- The result is logged with `pr_info()` before returning.

## Dependencies
- Open Firmware device-tree APIs.
- Generic Linux secure-boot interfaces and PowerPC secure-boot declarations.

## Integration Points
- `arch_get_secureboot()` is the architecture-facing hook expected by generic secure-boot consumers.
- Other PowerPC secure-variable or integrity code can query these helpers to gate behavior.

## Risks
- The helpers log on every call, which can be noisy if queried frequently.
- Property semantics differ between legacy integer encodings and newer boolean properties.
- Missing or inconsistent firmware nodes quietly turn into `false`.

## Test/Build Signals
- No initcall exists; behavior is exercised only when another subsystem queries the helpers.
- Build-time correctness mostly depends on OF support and the architecture secure-boot headers being present.

# Research: sources/linux/drivers/s390/net/qeth_core_mpc.c

## Purpose

`qeth_core_mpc.c` provides the static MPC/IPA wire templates and human-readable IPA command/return-code lookup helpers used by the qeth core. It does not drive hardware directly; it supplies byte-exact command skeletons for IDX, CM, ULP, DM, and IPA setup plus diagnostic text for control-path logging.

## Important APIs/Data Structures

- `IDX_ACTIVATE_READ[]` and `IDX_ACTIVATE_WRITE[]` are fixed IDX activation templates for the read and write CCW channels.
- `CM_ENABLE[]`, `CM_SETUP[]`, `ULP_ENABLE[]`, `ULP_SETUP[]`, `DM_ACT[]`, and `IPA_PDU_HEADER[]` are fixed MPC protocol frames that `qeth_core_main.c` copies and patches with tokens, sequence numbers, destination addresses, link numbers, and protocol type.
- `struct ipa_rc_msg` maps an IPA return code to a diagnostic message string.
- `struct ipa_cmd_rc_map` maps an IPA command to a command-specific return-code table. Command-specific tables cover adapter parameters, diagnostic assists, create/destroy address, VNICC, bridge-port IQD/OSA, MAC, IP, LAN, VLAN, and routing failures.
- `struct ipa_cmd_names` maps IPA command enum values to short command names.
- Public helpers are `qeth_get_ipa_msg()` and `qeth_get_ipa_cmd_name()`.

## Control Flow

- Command templates are treated as immutable constants. The core allocates a command buffer, copies a template into it, then patches fields through offset macros from `qeth_core_mpc.h`.
- `qeth_get_ipa_msg()` first looks for a command-specific message table via `qeth_ipa_cmd_rc_map`. If no command-specific entry matches the return code, it searches the default table and finally returns the default unknown-error entry.
- `qeth_get_ipa_cmd_name()` linearly searches `qeth_ipa_cmd_names` and returns the fallback `unknown` entry for unmapped command values.
- The lookup helpers are called from the core control receive path when logging IPA command success and failure.

## Dependencies

- `qeth_core_mpc.h` supplies all command enums, return-code enums, array declarations, template sizes, and offset macros associated with these byte arrays.
- `<asm/cio.h>` and `<linux/module.h>` provide kernel and s390 context, though the file primarily contains constants and lookup helpers.
- `ARRAY_SIZE()` and enum constants from the included headers are used to keep lookup tables bounded.

## Integration Points

- `qeth_core_main.c` consumes the byte templates in IDX activation, MPC initialization, IPA command allocation, and data-manager activation.
- The diagnostic lookup helpers are used by the control-path logger to produce readable debug-feature messages for IPA replies.
- The header declares these arrays and helpers so all qeth core users share one authoritative protocol-template definition.

## Risks

- The byte arrays encode hardware protocol contracts. Any accidental byte, length, or offset mismatch can break adapter activation before higher-level qeth code is reached.
- The arrays are patched by offset macros rather than structured C fields, so template layout and macro offsets must evolve together.
- Return-code values are reused across command families. `qeth_get_ipa_msg()` intentionally checks command-specific tables first; moving codes between tables can change diagnostics without changing behavior.
- The lookup tables rely on a final fallback element (`IPA_RC_FFFF` and `IPA_CMD_UNKNOWN`). Removing or reordering fallback entries would make unknown-code handling incorrect.

## Test/Build Signals

- Build signal: duplicate declarations between this file and `qeth_core_mpc.h` must match exactly for all exported byte arrays and helper prototypes.
- Bring-up signal: successful IDX/CM/ULP/DM activation proves the command templates and offsets remain coherent enough for the adapter to accept the setup sequence.
- Logging signal: IPA failures should render a specific command name and return-code message when a matching table entry exists, and a stable unknown fallback otherwise.
- Regression signal: any change to template bytes should be validated by qeth device online tests because unit-level compilation cannot prove wire-format correctness.

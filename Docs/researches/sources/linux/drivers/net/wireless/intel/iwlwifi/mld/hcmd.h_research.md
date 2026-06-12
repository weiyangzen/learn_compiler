# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/hcmd.h

## Purpose
This header centralizes MLD host-command submission helpers. It wraps `iwl_trans_send_cmd()` with MLD-specific policy for D3 state, locking, rfkill command behavior, and PDU command construction.

## Important APIs/data structures
- `iwl_mld_send_cmd()` is the core inline wrapper around transport command submission.
- `__iwl_mld_send_cmd_with_flags_pdu()` builds a single-fragment `struct iwl_host_cmd`.
- `iwl_mld_send_cmd_with_flags_pdu()`, `iwl_mld_send_cmd_pdu()`, and `iwl_mld_send_cmd_empty()` are variadic convenience macros that infer payload size when omitted.

## Control flow
Callers either pass a fully formed `struct iwl_host_cmd` to `iwl_mld_send_cmd()` or use the PDU helpers. Synchronous commands assert the `wiphy` mutex is held. Under `CONFIG_PM_SLEEP`, commands after D3 entry warn and fail with `-EIO`. All commands are tagged `CMD_SEND_IN_RFKILL` before reaching transport.

## Dependencies
The helpers depend on `struct iwl_mld`, `struct iwl_host_cmd`, transport command submission, `CMD_ASYNC`, `CMD_SEND_IN_RFKILL`, and optional PM sleep state in `mld->fw_status`.

## Integration points
Nearly every file in this subset uses these helpers to send firmware commands: MAC, link, key, LED, MCC, low latency, and firmware configuration. The header is the policy choke point for command submission from MLD code.

## Risks
The size-inference macro assumes `data` points to the exact command struct unless an explicit length is supplied. Synchronous callers must hold the `wiphy` lock, while async command callers must set `CMD_ASYNC` deliberately. D3 rejection is compile-time conditional.

## Test/build signals
Compiler coverage validates macro expansion and type visibility. Runtime lockdep warnings indicate missing `wiphy` locking. PM tests should verify commands are rejected after D3 entry.

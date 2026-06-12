# Research: sources/linux/drivers/char/ipmi/ipmi_si_sm.h

## Purpose
Defines the contract between the higher-level SI policy code and concrete low-level transport state machines such as KCS, SMIC, and BT.

## Important APIs/data structures
- `enum si_sm_result`: normalizes event-loop outcomes such as immediate retry, delayed retry, transaction complete, idle, hosed, and attention pending.
- `struct si_sm_handlers`: function table for a transport implementation, including `init_data`, `start_transaction`, `get_result`, `event`, `detect`, `cleanup`, and `size`.
- Opaque `struct si_sm_data`: private per-state-machine storage.
- Exported handler tables: `kcs_smi_handlers`, `smic_smi_handlers`, `bt_smi_handlers`.

## Control flow
- Higher layers allocate `size()` bytes, call `init_data()` to learn required I/O space, then drive the state machine through `start_transaction()` and repeated `event()` calls.
- `event()` results tell the caller whether to poll immediately, delay, finish the transaction, or mark the transport broken.
- `get_result()` extracts the completed response after `SI_SM_TRANSACTION_COMPLETE`.

## Dependencies
- Pulls in `ipmi_si.h` for `struct si_sm_io` and shared SI declarations.

## Integration points
- Central abstraction layer used by all SI transports and by the common SI scheduling/policy logic.
- Makes the individual protocol engines swappable while preserving one upper-layer interface.

## Risks
- The header documents timing and return semantics but cannot enforce them; misbehaving implementations can deadlock or corrupt higher-level policy.
- `struct si_sm_data` is opaque, so lifecycle correctness depends on every implementation honoring `size()` and `cleanup()`.

## Test/build signals
- Build signal is the explicit list of required callbacks; transport implementations fail obviously if they do not define a handler table.
- Runtime signal is primarily encoded through `enum si_sm_result`, especially `SI_SM_HOSED` and `SI_SM_ATTN`.

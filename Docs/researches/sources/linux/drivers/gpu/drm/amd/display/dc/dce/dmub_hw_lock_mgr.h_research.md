# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dmub_hw_lock_mgr.h

## Purpose
- Declares the DMUB hardware lock command helpers and lock-policy queries used by display update paths.
- Documents the distinction between inbox1 DMUB lock ownership and inbox0 interlock signaling.

## Important APIs/Data Structures
- `dmub_hw_lock_mgr_cmd()` is the ring-buffer command interface using `union dmub_hw_lock_flags` and `struct dmub_hw_lock_inst_flags`.
- `dmub_hw_lock_mgr_inbox0_cmd()` accepts `union dmub_inbox0_cmd_lock_hw` for fast inbox0 locking.
- `should_use_dmub_inbox1_lock()`, `should_use_dmub_inbox0_lock_for_link()`, `dmub_hw_lock_mgr_does_link_require_lock()`, and `dmub_hw_lock_mgr_does_context_require_lock()` expose policy decisions.
- Uses forward/included DC types `struct dc`, `struct dc_link`, `struct dc_state`, and `struct dc_dmub_srv`.

## Control Flow
- No runtime logic lives in the header; callers use the policy helpers to decide whether to send lock/unlock commands around sensitive programming.
- The function comments define expected return semantics and command-path differences.

## Dependencies
- Includes `dc_dmub_srv.h` and `core_types.h` for DMUB command data and DC object definitions.
- Depends on DMUB command unions and lock flag structures provided by DMUB headers included through those files.

## Integration Points
- Shared by hardware sequencing code that must coordinate with firmware for PSR and Replay.
- The context-level helper supports whole-state decisions before iterating individual links or streams.

## Risks
- Header comments note inbox0 is not functionally equivalent to inbox1 because DMUB does not own the relevant register programming; callers must choose the right semantic path.
- Signature or data-structure changes require synchronized updates in every lock caller and the C implementation.

## Test/Build Signals
- Compile success confirms all lock callers agree on command and policy signatures.
- Runtime validation comes from lock path selection and absence of PSR/Replay update races.

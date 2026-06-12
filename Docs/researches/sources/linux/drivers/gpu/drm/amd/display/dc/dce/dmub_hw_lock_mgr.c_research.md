# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dmub_hw_lock_mgr.c

## Purpose
- Implements helper logic for DMUB hardware locks used around PSR, Replay, and embedded-panel programming sequences.
- Provides both inbox1 ring-buffer lock commands and inbox0 fast lock commands, plus policy helpers deciding when locks are required.

## Important APIs/Data Structures
- `dmub_hw_lock_mgr_cmd()` builds a `DMUB_CMD__HW_LOCK` ring-buffer command with lock flags, instance flags, client id, and release state.
- `dmub_hw_lock_mgr_inbox0_cmd()` sends a packed inbox0 lock command and waits for an inbox0 acknowledgement.
- `dmub_hw_lock_mgr_does_link_require_lock()` checks link PSR/Replay settings and embedded signal type.
- `dmub_hw_lock_mgr_does_context_require_lock()` scans a `struct dc_state` stream list for any link that requires locking.
- `should_use_dmub_inbox1_lock()` and `should_use_dmub_inbox0_lock_for_link()` select the command path based on DMUB service availability, ASIC version, hooks, and firmware feature bits.

## Control Flow
- Lock command execution zeroes a command, fills header/payload fields, copies instance flags, sets `should_release` on unlock, and waits for DMUB command completion.
- Inbox0 execution clears the previous ack, writes the inbox0 command register payload, and blocks until the ack arrives.
- Policy checks first determine whether firmware and DC hooks support inbox0 lock; otherwise inbox1 may be used on pre-DCN 4.01 hardware if the link requires a lock.
- Context-level lock requirement scans every active stream and short-circuits on the first lock-requiring link.

## Dependencies
- Includes `dmub_hw_lock_mgr.h`, `dc_dmub_srv.h`, `dc_types.h`, and `core_types.h`.
- Depends on DMUB firmware metadata feature bits, DC HWSS lock hooks, and helpers such as `dc_get_edp_links()` and `dc_is_embedded_signal()`.
- Uses DC PSR version and Replay settings embedded in `struct dc_link`.

## Integration Points
- Used by display update paths that need DMUB coordination for PSR SU, PSR1 single-eDP cases, and Replay on embedded links.
- Integrates with both ring-buffer DMUB commands and low-latency inbox0 command registers.
- Context scanning allows atomic/check paths to know whether a whole state transition requires lock handling.

## Risks
- Lock policy is feature- and ASIC-version-sensitive; wrong routing can either skip required protection or use an unsupported command path.
- `dmub_hw_lock_has_inbox0_lock()` requires multiple hooks and firmware feature bits; partial initialization produces fallback behavior.
- Single-eDP PSR1 special handling depends on current eDP link enumeration.

## Test/Build Signals
- Build success validates DMUB lock command structures and DC link/context type usage.
- Runtime signals include no display corruption during PSR/Replay updates, successful inbox0 acknowledgements, and no DMUB command timeouts.
- Regression coverage should include PSR SU, PSR1 single and multi-eDP, Replay embedded links, DCN 4.01+ policy, and firmware with/without inbox0 lock support.

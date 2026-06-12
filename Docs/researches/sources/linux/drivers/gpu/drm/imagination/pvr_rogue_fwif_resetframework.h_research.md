# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_fwif_resetframework.h

## Purpose
This header defines a small firmware reset-framework command payload for restoring compute-related register state. It packages CDM control-stream or user-mode queue registers into a firmware-visible structure.

## Important APIs/Data Structures
- `struct rogue_fwif_rf_registers` stores CDM register values:
  - A union of `cdmreg_cdm_cb_base` and `cdmreg_cdm_ctrl_stream_base`.
  - `cdmreg_cdm_cb_queue`.
  - `cdmreg_cdm_cb`.
- `struct rogue_fwif_rf_cmd` wraps the register block as the final member of a containing command.
- `ROGUE_FWIF_RF_CMD_SIZE` exposes the command size.

## Control Flow
There is no function-level control flow. The intended data flow is that a command owner fills the register block, then firmware consumes it during reset or resume handling. The union supports two command modes: user-mode compute queue base or control-stream base.

## Dependencies
The file includes `<linux/bits.h>`, `<linux/types.h>`, and `pvr_rogue_fwif_shared.h`. It uses `u64` and `__aligned(8)`.

## Integration Points
`struct rogue_fwif_fwcommoncontext` in the main FWIF header carries an `rf_cmd_addr` field for framework register updates. This reset-framework command is the payload that can live behind that address for compute/CDM restart state.

## Risks
- The comment states `fw_registers` must be the last member of the containing structure; extending `rogue_fwif_rf_cmd` after it would break size and copy assumptions.
- The union member selected must match the CDM mode. Mixing control-stream and user-mode queue semantics would restore the wrong base address.
- No local layout-check header validates offsets, so ABI drift would be caught only by consumers or firmware behavior.

## Test/Build Signals
- Kernel build validates types and alignment syntax.
- Reset/resume tests for compute work, especially user-mode queue versus control-stream mode, are the meaningful runtime signal.
- Static review should confirm any containing command copies exactly `ROGUE_FWIF_RF_CMD_SIZE`.

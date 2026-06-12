# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_rl_admin.c

## Purpose
Translates RL SLA objects into firmware admin messages and handles the initial RL firmware handshake that returns active slice counts.

## Important APIs/Data Structures
Public helpers are `adf_rl_send_admin_init_msg`, `adf_rl_send_admin_add_update_msg`, and `adf_rl_send_admin_delete_msg`.

## Control Flow
Init sends the RL admin init command and copies returned slice counts into the internal `rl_slice_cnt`, with a special mapping that treats UCS slices as the symmetric-crypto token basis. Add/update allocates a coherent parameter block, computes PCIe/slice/AE limits from the SLA object, fills the firmware request header, sends the admin command, then frees the DMA buffer. Delete forwards a simple node-id/node-type removal command.

## Dependencies
Uses admin transport helpers, DMA-coherent memory, and RL token calculators from `adf_rl.c`.

## Integration Points
Called exclusively by the RL core after local validation and CSR assignment.

## Risks
A mismatch between local token calculations and firmware expectations will produce incorrect enforcement despite otherwise successful admin commands.

## Test/Build Signals
Successful admin command completion and sensible runtime rate-limiting behavior are the validation signals.

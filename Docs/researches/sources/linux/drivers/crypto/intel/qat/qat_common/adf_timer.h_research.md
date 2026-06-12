# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_timer.h

## Purpose
Declares the lightweight timer context and public start/stop APIs for the internal firmware sync timer.

## Important APIs/Data Structures
`struct adf_timer`, `adf_timer_start`, and `adf_timer_stop`.

## Control Flow
Header only.

## Dependencies
Depends on ktime and delayed-work definitions.

## Integration Points
Included by common init and heartbeat code.

## Risks
Minimal; structure layout is only shared with the implementation and direct field users like heartbeat debugfs.

## Test/Build Signals
Successful compilation and timer lifecycle behavior.

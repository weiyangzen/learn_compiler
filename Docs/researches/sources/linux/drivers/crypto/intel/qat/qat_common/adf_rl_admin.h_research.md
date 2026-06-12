# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_rl_admin.h

## Purpose
Declares the firmware-facing RL admin helper APIs.

## Important APIs/Data Structures
Init/add-update/delete admin message helpers and related forward declarations for RL structures.

## Control Flow
Header only.

## Dependencies
Depends on forward declarations rather than pulling in all RL internals.

## Integration Points
Included by `adf_rl.c` and possibly hardware-specific RL setup code.

## Risks
Low risk beyond declaration drift.

## Test/Build Signals
Successful linkage with RL core.

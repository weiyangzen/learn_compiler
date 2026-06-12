# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_bank_state.h

## Purpose
This header defines the serialized snapshot format for one transport bank, including ring pointer/config state and bank-level interrupt/exception/arbitration registers.

## Important APIs/Data Structures
Important data structures are `ring_config` and `adf_bank_state`. The important APIs are the exported save/restore prototypes.

## Control Flow
There is no runtime flow here; the paired source interprets this structure as the full set of state needed to reconstitute one bank after reset.

## Dependencies
It depends on basic kernel types and the global ring-count constant.

## Integration Points
It is the shared data contract between family hw-data callbacks and the generic bank-state implementation.

## Risks
The main risk is under-capturing the true hardware state if future families need more registers preserved than the structure currently stores.

## Test/Build Signals
Signals are successful build inclusion by bank-state code and family hw-data. There are no tests in the header.

# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_ras.h

## Purpose
This header is the register map and bitfield catalog for generation-4 RAS support. It names the PMISC and ARAM status/mask registers that `adf_gen4_ras.c` programs and decodes.

## Important APIs/Data Structures
- Error-source masks for `ERRSOU0-3`.
- Register offsets and bit masks for AE correctable/uncorrectable logs, CPP command parity, RI/TI memory parity, SSM interrupts, slice-hang and soft-parity paths, SER, CFC, ARAM, ATU fault status, and many subordinate domains.
- Declaration `void adf_gen4_init_ras_ops(struct adf_ras_ops *ras_ops);`.

## Control Flow
There is no executable control flow beyond macro composition. The header encodes the taxonomy that the implementation uses to fan out interrupt handling and to decide whether an event is correctable, uncorrectable, or fatal.

## Dependencies
It includes `linux/bits.h` and forward-declares `struct adf_ras_ops`.

## Integration Points
This header is the shared contract between the implementation file and any other code that needs to understand gen4 RAS register meanings. It also indirectly shapes sysfs/debug reporting because the implementation increments severity-specific counters based on these masks.

## Risks
The file is large and dense with hardware constants; a single wrong mask can misclassify errors or fail to clear an interrupt source. Because the implementation relies on many compound masks, maintenance burden is high.

## Test/Build Signals
Successful compilation of `adf_gen4_ras.c` is the immediate build signal. Runtime confidence comes from being able to inject or observe distinct error classes and see the expected logging, clearing, and reset escalation.

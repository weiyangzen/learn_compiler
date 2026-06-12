# Research: sources/linux/drivers/soc/qcom/kryo-l2-accessors.c

## Purpose
This file exports serialized indirect accessors for Qualcomm Kryo L2 cache registers through ARM64 system registers.

## Important APIs/Data Structures
The file defines `L2CPUSRSELR_EL1` as the indirect register selector and `L2CPUSRDR_EL1` as the indirect data register. `l2_access_lock` is a raw spinlock serializing the selector/data pair. Exported APIs are `kryo_l2_set_indirect_reg()` and `kryo_l2_get_indirect_reg()`.

## Control Flow
Both accessors take the raw spinlock with IRQ save, write the requested L2 register address to the selector, execute an ISB, then write or read the data register. The setter executes another ISB after the data write before releasing the lock.

## Dependencies
The implementation is ARM64-specific and depends on `asm/sysreg.h`, barrier helpers, raw spinlocks, and `soc/qcom/kryo-l2-accessors.h`. Kconfig restricts it to `(ARCH_QCOM || COMPILE_TEST) && ARM64`.

## Integration Points
Other Qualcomm SoC code can call the exported GPL symbols to configure or inspect Kryo L2 registers without duplicating the indirect sysreg protocol. The raw spinlock protects shared CPU-local/system-register selector state from concurrent callers.

## Risks
Incorrect register addresses can access implementation-defined CPU registers with unpredictable effects. Missing barriers or locking would corrupt selector/data ordering, so the current sequence is central to correctness. The helpers are only meaningful on CPUs implementing these Kryo-specific registers.

## Test/Build Signals
Build with `CONFIG_QCOM_KRYO_L2_ACCESSORS=y` on ARM64. Runtime tests are hardware-specific and should be limited to known-safe registers, verifying that reads return expected values and writes are visible with no concurrent access corruption.

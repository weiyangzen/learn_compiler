# Research: sources/linux/drivers/nvmem/sprd-efuse.c

## Purpose
Implements Spreadtrum AP eFuse read/write NVMEM access for normal eFuse blocks, including power, program, auto-check, and hardware spinlock sequencing.

## Important APIs/data structures
`struct sprd_efuse_variant_data` defines accessible block count, secure block offset, and double-data support. `struct sprd_efuse` holds device, clock, hwspinlock, mutex, base, and variant data. Raw read/program helpers manipulate controller registers.

## Control flow
Probe maps MMIO, obtains hwspinlock and enable clock, stores match data, and registers writable byte-stride NVMEM. Reads lock, enable clock, power read path, optionally enable double mode, read the adjusted block, clear errors, power down, copy shifted bytes, disable clock, and unlock. Writes lock, enable clock, decide whether to lock the block based on full-block write size, program with magic/power/prog/auto-check, optionally lock the block, power down, clear magic, disable clock, and unlock.

## Dependencies
Uses clocks, hwspinlock, mutex, MMIO, delays, OF match data, and NVMEM provider core.

## Integration points
Matches `sprd,ums312-efuse`; kernel-visible blocks are offset past secure eFuse blocks according to variant data.

## Risks
Fuse writes are permanent; full-block writes lock the block to prevent reprogramming. The write path passes raw `offset` to `sprd_efuse_raw_prog()` rather than applying the normal block offset used by reads, which is a point to verify against hardware expectations. Shared-controller locking is mandatory.

## Test/build signals
Logs include hwspinlock timeout, read/write error status per block, missing clock/hwlock, and NVMEM registration failure.

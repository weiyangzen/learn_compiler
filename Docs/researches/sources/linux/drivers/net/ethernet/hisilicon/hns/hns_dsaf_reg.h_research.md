# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_reg.h

## Purpose
`hns_dsaf_reg.h` is the shared register and bitfield contract for the HNS DSAF, PPE, RCB, GMAC, and XGMAC hardware blocks. It maps hardware offsets, field masks/shifts, platform sizing constants, IRQ base indices, and MMIO helper primitives used by the DSAF driver stack.

## Important APIs/Data Structures
The file is mostly macro definitions. It defines topology constants such as DSAF port/VM/queue counts, common-device counts, and interrupt base indices. Register groups cover subsystem clock/reset syscon offsets, DSAF core/inode/SBM/XOD/VOQ/table/registers, PPE common/channel registers, RCB common/ring registers, GMAC registers, XGMAC configuration/stat registers, and bit positions/masks for each block. Helper APIs include `dsaf_write_reg()`, `dsaf_read_reg()`, `dsaf_write_syscon()`, `dsaf_read_syscon()`, `dsaf_set_reg_field()`, `dsaf_get_reg_field()`, and convenience macros like `dsaf_write_dev()`, `dsaf_read_dev()`, `dsaf_set_dev_bit()`, `dsaf_get_dev_bit()`, and `hns_mac_reg_read64()`.

## Control Flow
There is no driver lifecycle flow in this header. Runtime control flow in other files uses this header to perform read-modify-write sequences, read counters, program reset/clock/state registers, and dump hardware state. The bitfield helper macros modify local variables in-place before writes, which shapes call-site style throughout PPE, RCB, MAC, and DSAF code.

## Dependencies
It includes `linux/regmap.h` and uses Linux MMIO primitives such as `readl()`, `writel()`, `readq()`, `readb()`, and `writeb()`. The `dsaf_*_dev` macros require the passed object to contain an `io_base` member. Syscon helpers require a `struct regmap`.

## Integration Points
Every listed HNS DSAF implementation file depends on this register map. PPE uses PPE/RSS/QID fields; RCB uses descriptor, coalescing, interrupt, and common config offsets; XGMAC uses MAC/PCS/PMA offsets and bit fields; netdev paths use RCB ring head/tail/FBD register names through HNAE definitions and DSAF helpers. Ethtool register dump content is a direct projection of this header's offsets.

## Risks
This file is a hardware ABI surface: incorrect offsets, masks, shifts, or counts lead to silent MMIO corruption. The in-place `dsaf_set_field()` macro requires the first argument to be assignable and can surprise callers passing expressions. `hns_mac_reg_read64()` assumes XGMAC 64-bit stats start at `io_base + 0xc00`. Several masks use `1ULL` while register reads are 32-bit, so callers must avoid unintended truncation assumptions.

## Test/Build Signals
Build signals are broad because many DSAF files include this header. Runtime validation includes successful hardware reset/clock bring-up, expected descriptor queue operation, correct ethtool register dumps, stable XGMAC/GMAC counters, and no interrupt storms from bad mask/status offsets. Register dump sentinel placement in PPE/RCB/XGMAC is also a useful consistency check against these definitions.

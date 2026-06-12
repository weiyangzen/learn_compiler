# Research: sources/linux/drivers/net/fjes/fjes_regs.h

## Purpose

This header defines the fjes XSCT memory-mapped register layout, register bitfield unions, interrupt masks, and simple read/write helper macros used by the hardware implementation and diagnostics.

## Important APIs/Data Structures

- Register offsets include information registers (`XSCT_OWNER_EPID`, `XSCT_MAX_EP`), device control (`XSCT_DCTL`), command control (`XSCT_CR`, `XSCT_CS`, request/response/share-status address registers), and interrupt control (`XSCT_IS`, `XSCT_IMS`, `XSCT_IMC`, `XSCT_IG`, `XSCT_ICTL`).
- Bitfield unions `REG_OWNER_EPID`, `REG_MAX_EP`, `REG_DCTL`, `REG_CR`, `REG_CS`, and `REG_ICTL` decode register-specific fields.
- `enum REG_ICTL_MASK` defines interrupt causes and masks for info update, device stop, TX/RX stop request/done, RX data, and all interrupt bits.
- `enum REG_IS_MASK` defines the assert bit and source EPID mask for interrupt status.
- `rd32` and `wr32` provide local access macros around `fjes_hw_rd32` and `writel`.

## Control Flow

- This header does not execute by itself; `fjes_hw.c` and `fjes_ethtool.c` use offsets and masks to read/write MMIO registers.
- Command flow writes request/response buffer addresses and lengths, writes `XSCT_CR`, polls `XSCT_CS`, and checks error bits defined here.
- Interrupt flow reads `XSCT_IS`, interprets cause and source EPID masks, and writes mask set/clear or interrupt generator registers.

## Dependencies

- Linux bit operations and MMIO access expectations.
- Forward declaration of `struct fjes_hw` and implementation of `fjes_hw_rd32`.
- Hardware structures and command code in `fjes_hw.c`, plus register-dump code in `fjes_ethtool.c`.

## Integration Points

- `fjes_hw_init_command_registers` writes command buffer physical addresses using these offsets.
- `fjes_hw_reset`, `fjes_hw_issue_request_command`, `fjes_hw_raise_interrupt`, `fjes_hw_set_irqmask`, and `fjes_hw_capture_interrupt_status` are direct users.
- `fjes_intr` decodes interrupt causes using the masks defined here.
- `fjes_get_regs` exposes selected register values to ethtool using the same offsets.

## Risks

- Register offsets and bit definitions are hardware ABI; any mismatch with firmware/device documentation breaks command and interrupt handling.
- The helper macros assume a local variable named `hw`; use outside that convention would fail or access the wrong base pointer.
- Bitfield definitions over `__le32` can be compiler/endian sensitive; register reads/writes must remain aligned with the target architecture's kernel conventions.
- Interrupt masks combine high cause bits with low EPID bits for interrupt generation, so callers must avoid overlapping or out-of-range EPIDs.

## Test/Build Signals

- Build signal: all users must include this header in scopes where `hw` is available for `rd32`/`wr32`.
- Hardware signal: owner EPID and max EP reads should return valid values during probe.
- Command signal: CR/CS transitions should complete with expected request codes and error bits.
- Interrupt signal: generated and received interrupts should decode the same source endpoint and cause masks.

# Research: sources/linux/arch/mips/dec/kn02-irq.c

## Purpose
- Implements interrupt mask/unmask/ack support for the KN02 control-and-status-register interrupt block.

## Important APIs and Data Structures
- `cached_kn02_csr` mirrors the writable KN02 CSR bits.
- `init_kn02_irqs(int base)` assigns `kn02_irq_type` to the KN02 interrupt range.
- `kn02_irq_type` provides `irq_ack`, `irq_mask`, `irq_mask_ack`, and `irq_unmask`.

## Control Flow
- Initialization clears the KN02 I/O interrupt-enable bits, writes the cached CSR, and binds each KN02 interrupt line to `handle_level_irq`.
- Runtime masking and unmasking update the cached CSR bits and write the whole CSR back out.

## Dependencies
- Depends on KN02 CSR register layout and on generic IRQ descriptor setup.

## Integration Points
- Used from `dec/setup.c` for DS5000/200 style systems and paired with assembly cascade handling in `int-handler.S`.

## Risks
- Because some CSR bits are write-only, the cached mirror must stay authoritative; any out-of-band write would desynchronize software from hardware.

## Test/Build Signals
- Signals include correct KN02 CSR masking behavior and successful dispatch of DZ11, ASC, LANCE, and TC lines.

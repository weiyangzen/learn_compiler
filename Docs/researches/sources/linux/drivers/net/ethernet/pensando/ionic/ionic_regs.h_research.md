# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_regs.h

## Purpose

`ionic_regs.h` defines small MMIO register helpers for Ionic interrupt control and doorbell pages. It wraps register layout, bit definitions, and inline accessors used by LIF queue and interrupt management code.

## Important APIs/Data Structures

- `struct ionic_intr` describes one interrupt-control register block: coalescing init/current values, mask, credits, mask-on-assert, and reserved words.
- `IONIC_INTR_CTRL_REGS_MAX` and `IONIC_INTR_CTRL_COAL_MAX` bound interrupt-control register count and coalescing values.
- `enum ionic_intr_mask_vals` defines mask/unmask values.
- `enum ionic_intr_credits_bits` defines credit count mask, signed count mask, unmask flag, reset-coalesce flag, and combined rearm flag.
- Inline helpers: `ionic_intr_coal_init()`, `ionic_intr_mask()`, `ionic_intr_credits()`, `ionic_intr_clean()`, and `ionic_intr_mask_assert()`.
- `enum ionic_dbell_bits` and macros `IONIC_DBELL_QID()`/`IONIC_DBELL_RING()` build queue doorbell values.
- `ionic_dbell_ring()` writes a 64-bit doorbell value to a queue-type slot in the doorbell page.

## Control Flow

The file has no standalone runtime loop. Its inline functions perform direct MMIO writes/reads for higher-level flow: queue enable cleans credits and unmasks interrupts, NAPI completion returns credits and optionally rearms/unmasks, queue disable masks interrupts, and TX/RX/AdminQ paths ring doorbells by composing queue ID, ring, and producer index bits.

## Dependencies

The header includes `<linux/io.h>` for `ioread32()`, `iowrite32()`, and `writeq()`, and uses `WARN_ON_ONCE()` through normal kernel includes. Callers pass already mapped `__iomem` pointers, usually from `ionic_dev` register setup or LIF doorbell page mapping.

## Integration Points

- `ionic_lif.c` uses interrupt helpers during queue allocation, enable/disable, NAPI completion credit return, coalescing/DIM updates, and interrupt mask-on-assert setup.
- Queue initialization uses `IONIC_DBELL_QID()` to precompute queue doorbell values.
- AdminQ and TX/RX data-path code ring doorbells through `ionic_dbell_ring()` against `lif->kern_dbpage`.
- The register layout complements BAR and register block definitions from `ionic_if.h`.

## Risks

- MMIO access ordering and width matter: interrupt credits are 32-bit writes, while doorbells are 64-bit writes.
- `ionic_intr_credits()` clamps invalid credit counts after warning; repeated bad counts can hide CQ accounting bugs.
- Doorbell bit composition assumes queue IDs and indices fit masks; callers must ensure producer index masking.
- Incorrect interrupt mask/rearm sequencing can cause lost interrupts, interrupt storms, or stalled queues.

## Test/Build Signals

- Compile coverage should catch MMIO pointer type misuse and macro use across queue code.
- Runtime signals include successful interrupt allocation, NAPI completion with credits returned, coalescing updates, and doorbell-driven AdminQ/TX/RX progress.
- Stress tests should watch for stalled queues, missed completions, excess interrupts, or WARNs from overlarge interrupt credit counts.

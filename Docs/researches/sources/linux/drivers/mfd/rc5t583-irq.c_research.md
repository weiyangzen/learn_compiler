# Research: sources/linux/drivers/mfd/rc5t583-irq.c

## Purpose

This file implements interrupt support for the Ricoh RC5T583 PMIC. It maps PMIC interrupt groups to Linux nested IRQs, caches mask and GPIO edge configuration registers, handles the parent IRQ by reading/clearing PMIC status registers, and dispatches enabled nested IRQs.

## Important APIs/Data Structures

- `enum int_type` identifies SYS, DCDC, RTC, ADC, and GPIO interrupt master groups.
- Register-address arrays `irq_en_add[]`, `irq_mon_add[]`, `irq_clr_add[]`, and `gpedge_add[]` drive group-specific register access.
- `struct rc5t583_irq_data` maps each logical IRQ to master bit, enable bit, mask register index, and group index.
- `rc5t583_irq_chip` implements mask, unmask, bus lock/sync unlock, GPIO edge type programming, and wake propagation.
- `rc5t583_irq_init()` is the entry point called by the core driver to initialize nested IRQs and request the parent interrupt.

## Control Flow

- `rc5t583_irq_init()` requires a nonzero IRQ base, initializes the IRQ mutex, writes cached enable and edge registers, disables master interrupts, clears pending interrupt registers, assigns base/parent IRQ, installs chip data and handlers for every nested IRQ, and requests a threaded parent IRQ.
- Mask/unmask operations update cached enable and master bits under the irq bus lock; `rc5t583_irq_sync_unlock()` writes all cached edge, enable, and master registers back to hardware.
- `rc5t583_irq_set_type()` only accepts edge triggers for GPIO IRQs and updates cached `GPEDGE` fields before unmasking.
- The parent handler reads master interrupt status, reads relevant group status registers, converts RTC bit layout, clears status, merges GPIO falling/rising status, and calls `handle_nested_irq()` for enabled pending logical IRQs.

## Dependencies

- Depends on Linux IRQ core nested-thread APIs, threaded IRQ requests, mutexes, and RC5T583 register helpers from `<linux/mfd/rc5t583.h>`.
- Uses `rc5t583_read()` and `rc5t583_write()` provided by the RC5T583 core/header layer.
- Called by `rc5t583.c` after regmap setup and platform-data validation.

## Integration Points

- Child devices such as key, RTC, GPIO, and regulators receive IRQ numbers derived from `pdata->irq_base`.
- Wake configuration for nested IRQs delegates to the parent chip IRQ through `irq_set_irq_wake()`.
- GPIO edge configuration is synchronized with GPIO child usage through the shared PMIC registers.
- The parent core continues probing even if IRQ init fails, so children may exist without working interrupts.

## Risks

- The code uses a fixed IRQ base model rather than an irqdomain, so platform data must reserve enough IRQ numbers.
- Cached mask bookkeeping is delicate; `group_irq_en` and `intc_inten_reg` must stay consistent or groups may remain masked.
- RTC status bits are remapped manually, making this a high-risk area for bit-order mistakes.
- `gpedge_add[]` contains the same register value twice, which may be intentional or a latent register-index issue.
- Non-GPIO interrupt type changes return `-EINVAL`; callers must not expect level reconfiguration.

## Test/Build Signals

- Build signal: RC5T583 core/header helpers must provide register access and storage fields used by the IRQ code.
- Init signal: no IRQ support is reported when `irq_base` is zero; otherwise nested IRQs should be requestable.
- Runtime signal: parent IRQ activity should produce nested IRQ callbacks only for pending and enabled logical IRQs.
- GPIO signal: rising/falling edge requests should update GPEDGE registers during bus sync unlock.

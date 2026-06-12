# Research: sources/linux/drivers/pinctrl/mediatek/mtk-eint.h

## Purpose
This header defines the MediaTek EINT data model and public helper API used by MediaTek pinctrl drivers. It also provides no-op stubs when `CONFIG_EINT_MTK` is disabled.

## Important APIs/Data Structures
- `struct mtk_eint_regs`: offsets for status, ack, mask, sensitivity, soft IRQ, polarity, domain enable, and debounce registers.
- `struct mtk_eint_hw`: hardware capabilities, including port mask/count, AP-visible EINT count, debounce count, and supported debounce times.
- `struct mtk_eint_pin`: per-line mapping to pin number, EINT instance/index, debounce capability, and dual-edge state.
- `struct mtk_eint_xt`: callbacks supplied by pinctrl code to map EINT lines to GPIOs, read GPIO state, and set EINT mode.
- `struct mtk_eint`: runtime EINT controller state shared by the EINT implementation and pinctrl drivers.
- Public helpers: `mtk_eint_do_init`, suspend/resume, debounce programming, and IRQ lookup.

## Control Flow
The header itself has no runtime control flow. At compile time, `IS_ENABLED(CONFIG_EINT_MTK)` chooses between real function declarations and inline `-EOPNOTSUPP` stubs. Runtime control flow is supplied by `mtk-eint.c`.

## Dependencies
It depends on IRQ domain declarations and, through structure fields, Linux device, GPIO chip, and MMIO concepts supplied by including source files. It is included by MediaTek pinctrl implementations that need EINT integration.

## Integration Points
Common pinctrl code and SoC descriptors populate `struct mtk_eint` and use the public helpers. GPIO chips call into the EINT helper path for `to_irq` and debounce support. The stub path lets pinctrl code compile when EINT support is unavailable, while making runtime EINT operations fail explicitly.

## Risks
The structures are a tight ABI within the driver family: mismatched `ap_num`, `db_cnt`, `pins`, or `base` data causes EINT setup failures or wrong IRQ routing. Stub behavior must be handled by callers, otherwise GPIO IRQ or debounce features may silently disappear when `CONFIG_EINT_MTK` is disabled.

## Test/Build Signals
Build should be checked with `CONFIG_EINT_MTK` enabled and disabled. Runtime validation should ensure that populated `struct mtk_eint_hw` and `struct mtk_eint_pin` data produce valid IRQ domains, and that callers tolerate `-EOPNOTSUPP` from the stub configuration.

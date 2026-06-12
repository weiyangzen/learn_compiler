# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_wed_ops.c

## Purpose
This small file provides the global exported WED operations hook used by MediaTek SoC networking and WLAN components. It owns the single RCU-protected `mtk_soc_wed_ops` pointer and exports it to GPL modules.

## Important APIs/Data Structures
The only data object is `const struct mtk_wed_ops __rcu *mtk_soc_wed_ops`. The type is declared by `<linux/soc/mediatek/mtk_wed.h>`. `EXPORT_SYMBOL_GPL(mtk_soc_wed_ops)` makes the hook visible to other kernel objects.

## Control Flow
There is no executable control flow in this file. It participates in control flow indirectly: producers assign or clear the RCU pointer elsewhere, and consumers dereference it under the expected RCU discipline to call WED operations.

## Dependencies
The file depends on `<linux/kernel.h>` and the public MediaTek WED SoC header. It relies on RCU annotation semantics but does not itself call RCU primitives.

## Integration Points
This symbol is the rendezvous point between WED implementation code and other drivers that want to discover WED acceleration operations. In the listed subset, `mtk_wed_mcu.c`, `mtk_wed_wo.c`, and `mtk_wed_wo.h` define WO behavior that would be reachable through broader WED device setup once the ops are registered.

## Risks
Because this file only declares storage, correctness depends on all external readers and writers using RCU-safe access. A bad assignment lifetime or non-RCU dereference would not be caught here. There is also no local initialization beyond the zeroed global pointer, so all availability semantics are external.

## Test/Build Signals
Compilation validates that `struct mtk_wed_ops` is visible from the public header. Link tests should ensure exactly one definition of `mtk_soc_wed_ops` exists and dependent modules resolve the GPL export. Runtime tests should verify that consumers handle a NULL ops pointer and that unregister paths synchronize with readers.

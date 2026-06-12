# Research: sources/linux/drivers/net/wireless/ath/ath10k/snoc.h

## Purpose
Defines SNOC-specific private state, pipe state, target information, flags, and public hooks used by the WCN3990 SNOC backend.

## Important APIs/Data Structures
Key structures include `ath10k_snoc_drv_priv`, `snoc_state`, `ath10k_snoc_pipe`, `ath10k_snoc_target_info`, `ath10k_snoc_ce_irq`, and `ath10k_snoc`. Flags track registration, unregistering, modem stopped state, recovery, and host-capability quirks. The header declares `ath10k_snoc_fw_indication()` and `ath10k_snoc_fw_crashed_dump()`.

## Control Flow
The header has no runtime flow. Its fields are populated by SNOC probe/resource setup, consumed by HIF start/stop/power paths, and mutated by QMI firmware indications, IRQ/NAPI handling, modem notifications, and crash dump code.

## Dependencies
Includes ath10k hardware, CE, and QMI headers plus Linux notifier support. Forward declarations avoid forcing all regulator, clock, and pwrseq definitions into consumers.

## Integration Points
`ath10k_snoc_priv()` maps generic `ath10k->drv_priv` to SNOC state. The embedded `ath10k_ce`, QMI pointer, notifier block, CE IRQ array, and pending bitmap are the core bridge between platform resources and ath10k common layers.

## Risks
The private structure owns many lifetimes at once: mapped IO, CE pipes, timers, QMI, notifiers, power resources, and firmware memory mappings. Incorrect cleanup ordering can leak IRQs or touch freed resources during recovery. Flag semantics are shared with `snoc.c`, so additions need careful recovery/remove review.

## Test/Build Signals
Compilation validates declarations against `snoc.c`. Runtime validation is indirect: successful probe/remove, QMI ready/down handling, CE interrupt service, and firmware crash dumping all depend on this state layout.

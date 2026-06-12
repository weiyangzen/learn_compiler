# Research: sources/linux/drivers/net/ipa/ipa_interrupt.c

## Purpose
`ipa_interrupt.c` manages IPA-core interrupts distinct from GSI interrupts. It masks, unmasks, acknowledges, and dispatches supported IPA IRQ sources, including microcontroller interrupts and TX suspend interrupts used by RX endpoint suspend behavior.

## Important APIs/Data Structures
`struct ipa_interrupt` stores the owning `struct ipa`, Linux IRQ number, enabled IPA IRQ mask, and a bitmap of endpoints with TX suspend enabled. Public APIs include generic IPA IRQ enable/disable, Linux IRQ enable/disable, per-endpoint suspend interrupt enable/disable, suspend simulation, config/deconfig, and init/exit.

## Control Flow
`ipa_interrupt_init()` allocates an interrupt object and records the `"ipa"` platform IRQ. `ipa_interrupt_config()` binds the object to `ipa`, allocates the suspend bitmap, disables all IPA interrupt types in hardware, requests a threaded IRQ, enables device wakeup, and registers the IRQ as a wake IRQ. The threaded handler runtime-resumes the device, reads pending IPA IRQ status, processes only enabled bits, clears disabled pending bits, and autosuspends afterward.

`ipa_interrupt_process()` clears microcontroller interrupts before calling `ipa_uc_interrupt_handler()`. For TX suspend it clears per-endpoint suspend status first, then falls through to generic IPA IRQ clear. Suspend control updates `IRQ_SUSPEND_EN` per endpoint and enables/disables the global `IPA_IRQ_TX_SUSPEND` interrupt based on the active endpoint count.

## Dependencies
The file depends on platform IRQ lookup, threaded IRQs, runtime PM, wake IRQ support, IPA register helpers, endpoint count/availability bitmaps, microcontroller interrupt handling, and IPA version checks. IPA v3.0 lacks TX suspend status clear support.

## Integration Points
`ipa_main.c` calls config/deconfig during power-active hardware configuration. `ipa_endpoint.c` enables suspend IRQs when RX endpoints are enabled and disables them before channel stop. Endpoint aggregation workarounds can call `ipa_interrupt_simulate_suspend()`. `ipa_power.c` disables/enables the Linux IRQ around system suspend/resume.

## Risks
Incorrect enabled-mask handling can lose microcontroller or suspend events. The suspend bitmap update uses `__change_bit()`, so callers must pair enable/disable correctly. Runtime PM failure in the IRQ thread is warned and still goes to autosuspend put handling. Clearing TX suspend also clears endpoint-cause status, so ordering is significant.

## Test/Build Signals
Build checks cover register enum availability and IRQ API linkage. Runtime signals include successful `"ipa"` IRQ request, wake IRQ registration, no warnings for unavailable endpoints, microcontroller events reaching `ipa_uc_interrupt_handler()`, and TX suspend interrupts not storming after endpoint disable.

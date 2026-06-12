# Research: sources/linux/drivers/net/ipa/ipa_smp2p.c

## Purpose
`ipa_smp2p.c` implements IPA communication with the modem through Qualcomm SMP2P state bits and interrupts. It supports modem-initiated GSI setup readiness and modem power-state queries, including panic-time notification.

## Important APIs/Data Structures
`struct ipa_smp2p` stores IPA pointer, SMEM state handles/bits for valid and enabled power state, IRQ numbers for clock query and setup ready, notification state, a setup-disable mutex, and a panic notifier. Public APIs are `ipa_smp2p_init()`, `ipa_smp2p_exit()`, `ipa_smp2p_irq_disable_setup()`, and `ipa_smp2p_notify_reset()`.

## Control Flow
Init obtains SMEM state bits `"ipa-clock-enabled-valid"` and `"ipa-clock-enabled"`, allocates state, installs it in `ipa->smp2p`, requests the `"ipa-clock-query"` IRQ, registers a high-priority panic notifier, and optionally requests `"ipa-setup-ready"` when the modem loads GSI firmware. Clock query IRQ or panic notification calls `ipa_smp2p_notify()`, which records whether IPA runtime PM is active and updates enabled then valid SMEM bits.

Setup-ready IRQ runtime-resumes IPA and calls `ipa_setup()` unless setup already completed. `ipa_smp2p_irq_disable_setup()` disables the setup-ready IRQ once under a mutex, used during remove and modem crash cleanup. Notify reset drops any power reference and clears SMEM bits after modem reset.

## Dependencies
Dependencies include SMP2P/SMEM state APIs, threaded IRQs, panic notifier list, runtime PM, `ipa_setup()`, and microcontroller panic notification. It also relies on `ipa->setup_complete`.

## Integration Points
`ipa_main.c` initializes/exits SMP2P and uses setup-ready when firmware loading is modem-owned. `ipa_modem.c` disables setup-ready and resets notify state around SSR. Panic handling can call into IPA UC logic if IPA power was on.

## Risks
`pm_runtime_get_if_active()` can take a reference that must later be released by reset or exit. Setup-ready disable must interlock with IRQ execution to avoid setup racing with teardown. Power notification is one-shot until reset; stale `notified` state would prevent updated modem observations.

## Test/Build Signals
Runtime errors include missing/invalid SMEM state bits, IRQ request failures, and warnings from `ipa_setup()` in the setup-ready handler. Healthy signals include modem-loaded GSI setups completing after SMP2P IRQ and power-query state bits being reset after SSR.

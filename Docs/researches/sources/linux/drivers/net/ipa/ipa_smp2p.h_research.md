# Research: sources/linux/drivers/net/ipa/ipa_smp2p.h

## Purpose
`ipa_smp2p.h` declares the IPA SMP2P interface used for modem firmware-load readiness and modem power-state notification.

## Important APIs/Data Structures
The header forward-declares `struct ipa` and `struct platform_device`. Public functions are `ipa_smp2p_init()`, `ipa_smp2p_exit()`, `ipa_smp2p_irq_disable_setup()`, and `ipa_smp2p_notify_reset()`.

## Control Flow
The main driver initializes SMP2P after core subsystems and before hardware config. If the modem owns GSI initialization, the setup-ready IRQ path will later call IPA setup. Remove and crash cleanup disable the setup-ready IRQ, and modem restart resets notification state.

## Dependencies
The header only includes Linux types. Implementation depends on Qualcomm SMEM state, threaded IRQs, panic notifiers, runtime PM, and IPA setup/microcontroller APIs.

## Integration Points
`ipa_main.c` owns lifecycle and setup-ready behavior. `ipa_modem.c` uses IRQ disable and notify reset during SSR. The modem side observes SMEM state bits set by this subsystem.

## Risks
Callers should only call reset/disable after init has succeeded and `ipa->smp2p` is valid. The `modem_init` boolean changes whether setup-ready IRQ exists, so users must tolerate no-op setup IRQ disable.

## Test/Build Signals
Compile signals catch prototype drift. Runtime signals include successful setup-ready handling for modem-loaded firmware and correct cleanup without IRQ races during remove/SSR.

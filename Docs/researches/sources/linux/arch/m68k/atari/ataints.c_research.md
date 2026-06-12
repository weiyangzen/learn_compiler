# Research: sources/linux/arch/m68k/atari/ataints.c

## Purpose
Implements Atari interrupt setup, including base IRQ controller registration, MFP timer-D fanout, EtherNAT IRQ handling, and VME vector allocation.

## Important APIs/Data Structures
Defines `atari_irq_chip`, `atari_mfptimer_chip`, `atari_ethernat_chip`, `stmfp_base`, `atari_init_IRQ()`, `atari_register_vme_int()`, and `atari_unregister_vme_int()`. Also provides the Falcon HBL placeholder handler.

## Control Flow
`atari_init_IRQ()` declares the full user-vector range, registers the main irq_chip, initializes ST/TT MFP state, resets SCC if needed, configures SCU or Falcon HBL fallbacks, initializes sound and STDMA, registers timer-D polling IRQ fanout, and sets up EtherNAT IRQ lines. Runtime handlers either dispatch timer-D subinterrupts or manipulate the EtherNAT CPLD mask. VME registration hands out vector numbers from a bitmap.

## Dependencies
Depends on Atari hardware presence macros, MFP/SCC/SCU register definitions, `stdma_init()`, `atari_microwire_cmd()`, and generic IRQ helpers.

## Integration Points
Installed by `config_atari()` as `mach_init_IRQ`. Many Atari device drivers depend on the IRQ ranges and special timer-D polling scheme established here.

## Risks
The file mixes several interrupt domains and fallback hacks, especially Falcon HBL suppression and EtherNAT CPLD mapping. Wrong vector accounting or MFP setup can break broad classes of peripherals. The VME allocator appears to scan 32 bits but stops after 16, which is subtle.

## Test/Build Signals
Built for all Atari kernels. Validation is broad: MFP interrupts, timer polling, Falcon/TT differences, EtherNAT signaling, and VME interrupt allocation all need runtime exercise.

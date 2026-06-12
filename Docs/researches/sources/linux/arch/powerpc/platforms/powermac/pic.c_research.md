# Research: sources/linux/arch/powerpc/platforms/powermac/pic.c

## Purpose
This file implements PowerMac interrupt-controller support. On older systems it drives Apple PIC or cascaded Gatwick-style controllers; on newer Core99/G5 systems it configures MPIC/OpenPIC controllers; and on PPC32 sleep-capable machines it preserves interrupt masks across suspend/resume.

## Important APIs and Data Structures
- `struct pmac_irq_hw`: MMIO view of event, enable, ack, and level registers for classic Apple PIC blocks.
- Global PIC state: `pmac_irq_hw[]`, `ppc_lost_interrupts`, `ppc_cached_irq_mask`, `pmac_irq_cascade`, and `pmac_pic_host`.
- IRQ-chip operations in `pmac_pic`: startup, mask, ack, mask+ack, unmask, and retrigger.
- Discovery/setup entry points: `pmac_pic_probe_oldstyle`, `pmac_pic_probe_mpic`, `pmac_pic_init`.
- Suspend helpers on PPC32: `pmacpic_suspend`, `pmacpic_resume`, and syscore registration.

## Control Flow
`pmac_pic_init` first adjusts OF IRQ parsing workarounds for oldworld or BootX cases, then tries MPIC discovery, and falls back to oldstyle PIC probing on PPC32. The classic path determines whether the machine has Grand Central, OHare, or mac-io PIC blocks, maps controller registers, creates a linear IRQ domain, disables all sources, and optionally installs a cascade handler for the slave controller. Runtime IRQ dispatch reads event, level, and lost-interrupt state to locate the highest active IRQ and maps it through the IRQ domain. Suspend code saves the current enable mask, disables all sources except the PMU wake source when relevant, and restores masks on resume.

## Dependencies
- Linux IRQ core, IRQ domain support, syscore suspend hooks, OF IRQ parsing, and MPIC support.
- PowerMac feature calls are used when enabling MPIC blocks.
- Shared platform state such as `pmac_newworld`, `of_chosen`, and `psurge_secondary_virq`.

## Integration Points
- `pmac.h` declares `pmac_pic_init`, and machine setup code installs it during the PowerMac boot path.
- The file sets `ppc_md.get_irq` to either the classic PIC dispatcher or `mpic_get_irq`.
- Oldworld IRQ parsing support via `of_irq_parse_oldworld` bridges firmware interrupt descriptions to Linux IRQ mapping.
- Sleep/resume support plugs into syscore so it runs outside ordinary device-driver ordering.

## Risks
- Lost-interrupt handling is subtle: enabling a line that is already asserted requires explicit retrigger bookkeeping.
- Oldworld and BootX firmware quirks alter OF interrupt parsing behavior and can easily break mapping if assumptions change.
- Cascaded controllers and mixed level/edge handling increase the chance of ordering bugs during ack/unmask operations.
- Suspend logic only exists for specific PPC32 configurations, so behavior diverges significantly by build.

## Test/Build Signals
- Major compile-time splits on `CONFIG_PPC32`, `CONFIG_PM`, and `CONFIG_XMON`.
- Good runtime signals are successful controller discovery logs, correct cascade registration, stable IRQ delivery, and preserved wake/interrupt state across suspend on supported laptops.
- IRQ-domain creation and syscore registration provide clear integration points that should fail loudly if broken.

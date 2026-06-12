# Research: sources/linux/drivers/pmdomain/starfive/jh71xx-pmu.c

## Purpose
This driver provides generic PM-domain support for StarFive JH7110 PMU and always-on PMU/syscon power domains. It toggles PMU-controlled power bits and exposes onecell genpd providers.

## Important APIs/Data Structures
`struct jh71xx_domain_info` describes domain names, flags, and bit positions. `struct jh71xx_pmu_match_data` selects the domain table, status register, optional IRQ parser, and set-state operation. `struct jh71xx_pmu` owns MMIO, lock, IRQ, and provider data. `struct jh71xx_pmu_dev` wraps each genpd instance.

## Control Flow
Probe maps the PMU resource, initializes the spinlock, selects match data, optionally requests the IRQ and enables PMU interrupts, allocates genpd arrays, initializes each domain from its current bit state, and registers a onecell provider. Main PMU state changes write the ON or OFF request register, send the software encourage sequence, then poll `CURR_POWER_MODE`. AON PMU state changes directly set or clear bits in the switch register. Interrupt handling logs sequence, hardware request, software failure, hardware failure, and p-channel failure events, then clears status/event registers.

## Dependencies
The driver depends on platform MMIO resources, generic PM domains, OF match data, optional IRQ support, polling helpers, and `dt-bindings/power/starfive,jh7110-pmu.h` indices.

## Integration Points
Compatible strings `starfive,jh7110-pmu` and `starfive,jh7110-aon-syscon` select different state machines and domain tables. Consumers use the onecell provider indices for SYSTOP, CPU, GPUA, VDEC, VOUT, ISP, VENC, DPHY-TX, and DPHY-RX domains.

## Risks
The software encourage sequence must be written in the documented order under the spinlock; interruption or wrong masks can produce PMU failure interrupts. Main PMU polling uses a short 100 microsecond timeout. Always-on flags for SYSTOP and CPU must remain correct to avoid unsafe power requests.

## Test/Build Signals
Build with `CONFIG_JH71XX_PMU`. Runtime signals include successful provider registration, no `failed to power on/off` messages, IRQ logs only for expected events, and consumers resolving both main and AON PMU domains.

# Research: sources/linux/drivers/cpuidle/Kconfig

## Purpose
This top-level Kconfig file defines the generic CPU idle framework options, the governor choices, and the architecture-specific submenus that pull in per-platform cpuidle drivers.

## Important APIs/Data Structures
- `config CPU_IDLE` is the master framework switch.
- `config CPU_IDLE_GOV_LADDER`, `CPU_IDLE_GOV_MENU`, `CPU_IDLE_GOV_TEO`, and `CPU_IDLE_GOV_HALTPOLL` define governor availability.
- `config DT_IDLE_STATES` and `DT_IDLE_GENPD` gate DT-driven idle-state parsing and generic PM-domain support.
- `config HALTPOLL_CPUIDLE` selects the dedicated haltpoll driver for KVM guests.
- `config ARCH_NEEDS_CPU_IDLE_COUPLED` is the architecture hook that pulls in `coupled.c`.

## Control Flow
- Enabling `CPU_IDLE` exposes the generic framework and architecture-specific driver menus.
- The selected timer configuration determines whether ladder or menu is auto-selected by default, unless TEO is enabled.
- Architecture submenus source `Kconfig.arm`, `Kconfig.mips`, `Kconfig.powerpc`, and `Kconfig.riscv` based on the current target architecture.

## Dependencies
- Tied to architecture symbols such as `ARM`, `ARM64`, `MIPS`, `PPC`, and `RISCV`.
- Depends on generic PM domain support for `DT_IDLE_GENPD`.
- `HALTPOLL_CPUIDLE` depends on `X86 && KVM_GUEST`.

## Integration Points
- Controls whether `drivers/cpuidle/Makefile` compiles the framework and platform drivers.
- Exposes the DT idle-state and PM-domain toggles consumed by `cpuidle-arm.c`, `cpuidle-psci.c`, and `cpuidle-psci-domain.c`.
- Provides the build-time hook for the coupled-idle coordination layer.

## Risks
- Misconfigured defaults can leave a platform with only generic arch idle behavior and no platform cpuidle driver.
- `DT_IDLE_STATES` and `DT_IDLE_GENPD` are hidden booleans; their behavior depends on higher-level driver selection rather than direct user choice.

## Test/Build Signals
- Build signal is the presence or absence of compiled cpuidle objects based on the selected symbols.
- Runtime signals follow the selected governor and driver combination; for example, `HALTPOLL_CPUIDLE` should only be available in a suitable KVM guest.

# Research: sources/linux/arch/x86/platform/uv/uv_irq.c

## Purpose
This file implements a UV-specific IRQ domain that maps Linux IRQs to UV hub MMR-based MSI routing state.

## Important APIs/Data Structures
- `struct uv_irq_2_mmr_pnode` stores the hub MMR offset and pnode backing an IRQ.
- `uv_program_mmr()` encodes an `irq_cfg` into a UV route entry and writes it to the global MMR.
- `uv_setup_irq()` and `uv_teardown_irq()` are the exported allocation/teardown APIs.
- `uv_domain_ops` implements hierarchical IRQ-domain allocation, activation, deactivation, and free.

## Control Flow
- `uv_get_irq_domain()` lazily creates a named IRQ domain hierarchy on top of `x86_vector_domain`.
- Allocation validates the request type, allocates chip data, allocates the parent IRQ, optionally marks it `IRQ_NO_BALANCING`, and binds the UV IRQ chip.
- Affinity changes forward to the parent chip and then reprogram the UV route MMR.
- Deactivation masks the route entry and free tears down both chip data and the parent IRQ mapping.

## Dependencies
- Depends on x86 IRQ-domain infrastructure, APIC vector routing, and UV MMR write helpers.

## Integration Points
- Provides the platform-specific IRQ allocation path for UV devices that deliver interrupts through per-blade MMR-programmed routing.

## Risks
- Incorrect route programming can misdeliver or lose interrupts across large UV systems.
- The deactivate path computes a masked route entry and then calls `uv_program_mmr()`, so consistency with the route-entry layout is crucial.

## Test/Build Signals
- Built with `CONFIG_X86_UV`.
- Correct behavior is observed through successful IRQ allocation/affinity changes on UV hardware rather than local tests.

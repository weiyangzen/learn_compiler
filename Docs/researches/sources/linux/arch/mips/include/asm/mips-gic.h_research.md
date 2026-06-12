# Research: sources/linux/arch/mips/include/asm/mips-gic.h

## Purpose
This header defines the MIPS Global Interrupt Controller (GIC) programming interface for CPS systems. It exposes the shared/local/redirect block layout, many accessor generators, interrupt routing registers, and local-interrupt numbering helpers.

## Important APIs/data structures
- External `mips_gic_base` and `mips_gic_present()`.
- Region offsets/sizes: `MIPS_GIC_SHARED_OFS`, `LOCAL_OFS`, `REDIR_OFS`, `USER_OFS`.
- Accessor generators for shared, local, per-interrupt register, and bit-per-interrupt forms.
- Key registers: `config`, `counter`, polarity/trigger/dual-edge controls, mask/pending bits, `map_pin`, `map_vp`, local `ctl`, `pend`, `mask`, `rmask`, `smask`, `compare`, and shadow-set mappings.
- `enum mips_gic_local_interrupt` and `mips_gic_vx_map_reg()`.

## Control flow
1. Early boot maps the GIC base and callers check `mips_gic_present()`.
2. Accessor macros synthesize raw MMIO helpers for shared/local and redirect views.
3. Bit-per-interrupt helpers compute word offsets dynamically based on interrupt number and `mips_cm_is64`.
4. Interrupt code programs polarity, trigger mode, routing to pins/VPs, and local mask state through these helpers.
5. `mips_gic_vx_map_reg()` converts enum ordering into the register-block ordering for local-map registers.

## Dependencies
- Must be included through `asm/mips-cps.h`.
- Uses `BIT`, `BIT_ULL`, `GENMASK`, and `CPS_ACCESSOR_*`.
- Shares the `mips_cm_is64` runtime width decision for wide bitmaps/registers.

## Integration points
- Core interrupt-controller driver for CPS MIPS systems.
- Consumed by timer/perf/software interrupt routing code and by board code that wires the GIC base address.

## Risks
- The accessor macro layer is complex and any mistake in interrupt numbering, stride, or width can misroute interrupts globally.
- Shared vs redirect vs local views are easy to confuse.
- Correct behavior depends on `mips_cm_is64` matching the access width the kernel should use.

## Test/build signals
- Build signal is correct generation of the accessor helpers and inclusion through `mips-cps.h`.
- Runtime signals are working interrupt polarity/trigger configuration, routing, masking, and local timer/software interrupt delivery.

# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_d.h

## Purpose

This header is a generated register-address map for AMD BIF 3.0. It defines symbolic names for BIF, PCIe, PIF, PHY, scratch, strap, peer, performance, and configuration registers. It contains addresses only; it does not define bit masks, field shifts, structures, functions, or register access helpers.

The file lets driver code refer to stable symbolic names such as `mmBIF_RESET_EN`, `ixPCIE_LC_CNTL`, or `ixPB0_RX_LANE0_CTRL_REG0` instead of embedding numeric register offsets. It is part of the low-level AMDGPU hardware interface contract for ASICs using this BIF generation.

## Important APIs/Data Structures

The public API is the macro namespace:

- Include guard: `BIF_3_0_D_H`.
- `ixPB0_*` and `ixPB1_*` indexed-register macros for two PCIe/PIF blocks. Each block has the same register-name set and 187 definitions.
- `ixPCIE_*` and `ixPCIEP_*` macros for PCIe core and PCIe port indexed registers.
- `mm*` macros for memory-mapped register offsets, including BIF, BIOS scratch, CONFIG, HDP coherency flush, peer FB offsets, SMBus, interrupt, and performance monitor registers.

Major `ixPB0_*` and `ixPB1_*` families include:

- `DFT_*` debug and JIT injection registers.
- `GLB_*` global control, override, and SCI status override registers.
- `PIF_*` control, pairing, powerdown, override, sequence status, scratch, and TX PHY status registers.
- `PLL_*` LC/RO PLL control, override, and status override registers.
- `RX_*` global and per-lane receive control/status registers for lanes 0 through 15.
- `STRAP_*` strap registers for global, PLL, RX, and TX configuration.
- `TX_*` global and per-lane transmit control, override, coefficient, and status registers for lanes 0 through 15.

The `mm*` region includes BIF control/status names such as `mmBIF_FB_EN`, `mmBIF_RESET_EN`, `mmBIF_PERFMON_CNTL`, `mmBIF_PERFCOUNTER0_RESULT`, `mmBIF_BUSNUM_*`, `mmBIF_SSA_*`, and `mmBIF_XDMA_*`, plus general access helpers such as `mmMM_INDEX`, `mmMM_DATA`, `mmPCIE_INDEX`, and `mmPCIE_DATA`.

## Control Flow

There is no executable control flow. The include guard is the only compile-time conditional structure.

The implied operational flow is external to the file:

1. Driver code selects a symbolic register macro.
2. The selected offset is passed to an MMIO or indexed-register access helper.
3. A separate mask/shift header, if needed, describes fields inside the register.
4. Hardware sequencing, polling, and error handling occur in the caller.

The header therefore acts as a static lookup table encoded as preprocessor constants.

## Dependencies

This header has no includes and no direct dependency on kernel types. It depends on the AMDGPU register-access layer to interpret the numeric constants correctly as either MMIO offsets (`mm*`) or indexed register offsets (`ix*`).

It also depends on matching BIF 3.0 field-definition headers for callers that need to manipulate individual bits. Address-only macros cannot safely describe register value layout. Pairing this file with another BIF generation's mask header would be a hardware-contract mismatch.

The `ixPB0_*` and `ixPB1_*` macros intentionally reuse identical offsets for corresponding registers, which implies the block instance is selected by the access path rather than by unique macro values alone.

## Integration Points

The file integrates with AMDGPU code responsible for PCIe/BIF initialization, reset, link training, power management, BIOS scratch communication, peer addressing, interrupt control, and diagnostic/performance monitoring.

The `ixPCIE_*` group is relevant to PCIe link control, link status, flow control, replay/sequence tracking, PRBS diagnostics, straps, I2C access, and performance counters. The `ixPB*_*` groups are relevant to PIF lane bring-up, RX/TX lane control, PLL control, powerdown sequencing, debug status, and physical link overrides. The `mmBIF_*` and related `mm*` groups are relevant to BIF-level memory aperture setup, reset enablement, bus numbering, coherency flush, BACO/debug controls, and scratch registers.

Consumers should use the prefix as a routing hint: `mm` values go through memory-mapped register access, while `ix` values usually go through indexed access windows or block-specific indexed helpers.

## Risks

The primary risk is using an address in the wrong access domain. A numeric `ix*` offset passed to an `mm*` access path, or vice versa, may target the wrong register or do nothing useful.

Another risk is assuming uniqueness from macro values. `ixPB0_*` and `ixPB1_*` counterparts share the same numeric offsets, and some PCIe names also overlap numerically by design. The register block or index aperture is part of the addressing context even though it is not represented in the macro value.

Per-lane register families run through lane 15, but lane offsets are not perfectly linear across all groups. Code should use the named macros or a verified table rather than deriving every lane address arithmetically.

The header cannot express read-only, write-only, write-one-to-clear, reset-sensitive, or timing-sensitive semantics. Registers such as reset, powerdown, PLL, link training, interrupt, and scratch controls can have side effects that must be sequenced by caller logic.

Because this is a generated hardware ABI header, local edits carry high risk. A typo in a single hexadecimal offset can compile cleanly but redirect hardware programming to an unrelated register.

## Test/Build Signals

The basic build signal is that AMDGPU sources that include this BIF 3.0 address header preprocess and compile without missing macro errors. Since the file contains no functions, test value comes from compile coverage, static macro checks, and hardware-oriented integration tests.

Useful static checks include confirming that PB0 and PB1 register sets stay symmetric where intended, that macro names remain unique, and that generated offsets match the authoritative BIF 3.0 register specification.

Runtime signals include successful PCIe link initialization, stable lane training, correct bus-number programming, working BIOS scratch communication, functioning BIF reset/power paths, peer framebuffer offset programming, interrupt delivery, coherency flush behavior, and readable BIF/PCIe performance counters.

# Research: sources/linux/drivers/soc/bcm/brcmstb/biuctrl.c

## Purpose
Initializes Broadcom STB CPU BIU control registers during early boot. It tunes MCP credits/write pairing, enables B53/A72 read-ahead cache settings when appropriate, and preserves the BIU register state across sleep.

## Important APIs/Data Structures
Key state is `cpubiuctrl_base`, `mcp_wr_pairing_en`, and the selected `cpubiuctrl_regs` offset table. `enum cpubiuctrl_regs` names the register slots, while `b15_cpubiuctrl_regs`, `b53_cpubiuctrl_regs`, `b53_cpubiuctrl_no_wb_regs`, and `a72_cpubiuctrl_regs` map CPU family variants. `cbc_readl()` and `cbc_writel()` centralize guarded MMIO access.

## Control Flow
`brcmstb_biuctrl_init()` finds `brcm,brcmstb-cpu-biu-ctrl`, maps registers via `setup_hifcpubiuctrl_regs()`, applies write-pairing policy, enables RAC for B53/A72 systems, applies MCP credit/writeback tuning for compatible families, then registers syscore suspend/resume hooks when sleep is enabled.

## Dependencies
Depends on device tree CPU compatibility, `of_iomap()`, syscore PM, `CONFIG_CACHE_B15_RAC`, and `brcmstb_get_family_id()` from the Broadcom common support.

## Integration Points
Runs as `early_initcall`, before most drivers. It integrates with system suspend through `struct syscore_ops` and uses SoC family IDs exported by `common.c`.

## Risks
Wrong register table selection can write incorrect offsets. Unsupported CPUs cause `-EINVAL`. `cbc_readl()` returns all ones for unavailable registers, so save/restore logic relies on `cbc_writel()` skipping invalid offsets. RAC programming assumes at most four CPUs.

## Test/Build Signals
Built with Broadcom STB SoC support. Boot logs should show MCP write pairing state and RAC enablement on matching hardware. Suspend/resume validation should confirm credit/RAC/writeback registers survive sleep.

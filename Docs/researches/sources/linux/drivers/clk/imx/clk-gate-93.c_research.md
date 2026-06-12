# Research: sources/linux/drivers/clk/imx/clk-gate-93.c

## Purpose
Implements the i.MX93 LPCG-style gate primitive with awareness of low-power mode control, trust-zone/domain access restrictions, and optional shared reference counting.

## Important APIs/Data Structures
`struct imx93_clk_gate` stores the target register, bitfield description, lock, and optional `share_count`. The exported constructor `imx93_clk_gate()` chooses read-write or read-only ops based on `AUTHEN_OFFSET` security and whitelist bits.

## Control Flow
Enable/disable serialize on `imx_ccm_lock`, update `share_count` if present, and delegate actual hardware writes to `imx93_clk_gate_do_hardware()`. That helper either programs the low-power-mode register or the direct gate register depending on `CPULPM_EN`; `disable_unused` only gates hardware when the shared-use count is zero.

## Dependencies
Depends on MMIO, the shared i.MX clock lock, and the i.MX93 authentication register layout. Uses Linux common clock semantics like `CLK_OPS_PARENT_ENABLE` and `disable_unused`.

## Integration Points
Used by i.MX93 SoC clock drivers for domain-partitioned gates. It integrates with firmware/security policy by downgrading to read-only ops when Linux lacks permission.

## Risks
Read-only fallback happens dynamically based on authen bits, so a clock can register successfully but refuse future changes. Shared-count misuse can leave hardware enabled forever or trigger WARNs on underflow.

## Test/Build Signals
Exported symbol is the build signal. Runtime indicators are correct gating across low-power mode configurations and absence of share-count underflow warnings.

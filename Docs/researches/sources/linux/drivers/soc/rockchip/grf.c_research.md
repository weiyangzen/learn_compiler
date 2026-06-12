# Research: sources/linux/drivers/soc/rockchip/grf.c

## Purpose
Applies early default settings to Rockchip General Register Files and related syscon blocks so JTAG switching, PWM routing, VPU/USB/I3C defaults, and other SoC-specific mux behaviors match kernel expectations.

## Important APIs/Data Structures
- `struct rockchip_grf_value` describes one default write: text description, register offset, and hiword-mask value.
- `struct rockchip_grf_info` groups a defaults array and count.
- Per-SoC arrays cover RK3036, RK3128, RK3228, RK3288, RK3328, RK3368, RK3399, RK3566, RK3576, and RK3588 GRF variants.
- `rockchip_grf_dt_match[]` maps syscon compatible strings to default groups.

## Control Flow
`rockchip_grf_init()` runs at `postcore_initcall`, iterates all matching DT nodes, skips disabled nodes, resolves each node to a syscon regmap, and writes every default value from the matched group. Errors acquiring regmap abort initialization; individual write failures are logged but iteration continues.

## Dependencies
Depends on OF matching, syscon/regmap, Rockchip hiword-mask bitfield helpers (`FIELD_PREP_WM16_CONST`), and early initcall ordering.

## Integration Points
GRF syscon DT nodes with compatible strings such as `rockchip,rk3399-grf` or `rockchip,rk3588-sys-grf` receive default writes. Other subsystems then use the adjusted GRF state implicitly.

## Risks
These are unconditional defaults for enabled matching syscon nodes; incorrect values can break pinmux, USB, MMC, PWM, or debug behavior. The driver logs but does not fail on individual write errors, so partial configuration is possible.

## Test/Build Signals
Build with `CONFIG_ROCKCHIP_GRF`. Runtime validation uses debug logs for adjustments, absence of syscon lookup errors, and functional peripherals affected by the default bits.

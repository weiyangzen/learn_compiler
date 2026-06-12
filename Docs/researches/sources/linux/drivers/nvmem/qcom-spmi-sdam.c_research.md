# Research: sources/linux/drivers/nvmem/qcom-spmi-sdam.c

## Purpose
Registers Qualcomm SPMI SDAM memory as an NVMEM provider with constrained writable windows.

## Important APIs/data structures
`struct sdam_chip` stores parent regmap, config, base, and size. `sdam_is_valid()` restricts accesses to SDAM memory or trigger registers, while `sdam_is_ro()` blocks writes over read-only metadata registers.

## Control flow
Probe gets parent regmap, reads `reg` for base, reads hardware `SDAM_SIZE`, computes bytes as blocks times 32, fills NVMEM config, and registers. Reads and writes validate offset/length then call regmap bulk operations at base plus offset.

## Dependencies
Depends on parent PMIC regmap, OF `reg`, NVMEM provider core, and platform driver infrastructure.

## Integration points
Matches `qcom,spmi-sdam`; exposes byte-stride storage and PBS trigger set/clear single-byte accesses alongside main SDAM memory.

## Risks
Invalid ranges and writes spanning read-only registers fail. Size comes from hardware register and can make DT assumptions wrong. Regmap failures are logged and propagated.

## Test/build signals
Probe diagnostics cover missing regmap, missing base, failed size read, and failed NVMEM registration.

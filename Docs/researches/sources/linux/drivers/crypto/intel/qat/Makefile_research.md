# Research: sources/linux/drivers/crypto/intel/qat/Makefile

## Purpose
This Makefile is the top-level build router for Intel QAT drivers. It adds a shared include path and dispatches compilation to the common layer and each hardware-family subdirectory based on Kconfig symbols.

## Important APIs/Data Structures
- `subdir-ccflags-y := -I$(src)/qat_common` injects the shared QAT common headers into all child builds.
- `obj-$(CONFIG_CRYPTO_DEV_QAT) += qat_common/` wires in the cross-family support code.
- Family-specific `obj-*` lines enable `qat_420xx/` and the other hardware/VF subdirectories.

## Control Flow
- Building any family usually selects `CONFIG_CRYPTO_DEV_QAT`, which causes both `qat_common/` and the chosen family directory to compile.
- The Makefile itself contains no linking logic beyond subdirectory inclusion; each family directory owns its own composite-object definition.

## Dependencies
- Controlled by the Kconfig matrix in the sibling `Kconfig`.
- Depends on the shared header layout under `qat_common/` because the include path is globally injected.

## Integration Points
- This file is the boundary between generic QAT infrastructure and per-device hardware descriptions such as `qat_420xx/adf_420xx_hw_data.c`.
- The explicit include path shows that family code is expected to include common headers directly without relative path gymnastics.

## Risks
- A broad include path can hide missing include hygiene by making headers available everywhere.
- Changes to shared headers in `qat_common/` can trigger rebuilds across many subdirectories.

## Test/Build Signals
- The build signal for this file is that selecting a family symbol pulls in both shared and family-specific objects.
- Missing-header failures in child directories would indicate issues with the shared include-path contract.

# Research: sources/linux/include/linux/soc/ixp4xx/cpu.h

## Purpose
Provides Intel IXP4xx CPU identification and feature-mask helpers for platform and peripheral drivers.

## Important APIs/Data Structures
Processor ID masks identify IXP42x, IXP43x, and IXP46x families. Feature bits describe reset compensation, USB, crypto, HDLC/AAL/HSS/UTOPIA, NPE Ethernet, PCI, ECC/timesync, frequency limits, and RSA. Predicates test CPU family/revision, and `cpu_ixp4xx_features(struct regmap *rmap)` derives supported features.

## Control Flow
Drivers test CPU family or feature masks during initialization before enabling hardware blocks. On non-ARM builds, predicates and feature helper return zero for compile coverage.

## Dependencies
Depends on ARM CPUID access when built for ARM and on regmap access for feature discovery.

## Integration Points
IXP4xx Ethernet/NPE, PCI, crypto, USB, and board code use this to gate hardware-specific paths.

## Risks
Wrong masks can expose unsupported hardware or hide present features. Consumers must handle zero masks in non-target builds.

## Test/Build Signals
Build signals include ARM and non-ARM configurations. Runtime signals include predicates matching known silicon and drivers enabling only supported features.

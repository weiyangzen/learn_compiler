# Research: sources/linux/drivers/soc/lantiq/fpi-bus.c

## Purpose
This file implements the Lantiq XRX200 FPI bus platform driver. It configures RCU AHB endianness, disables FPI burst behavior in the crossbar, and populates child devices.

## Important APIs and Data Structures
`ltq_fpi_probe` is the main probe function. It maps the crossbar resource, looks up the `lantiq,rcu` syscon regmap, reads `lantiq,offset-endianness`, sets `RCU_VR9_BE_AHB1S`, writes the crossbar `XBAR_ALWAYS_LAST` register through `ltq_w32_mask`, and calls `of_platform_populate`.

## Control Flow
On compatible probe, the driver maps MMIO, configures optional RCU endianness via a phandle and offset property, disables FPI burst by clearing `XBAR_FPI_BURST_EN`, and creates child devices under the FPI node.

## Dependencies
The driver depends on platform/OF APIs, syscon/regmap, Lantiq SoC accessors from `lantiq_soc.h`, and a DT compatible of `lantiq,xrx200-fpi`.

## Integration Points
It integrates with an RCU syscon node referenced by `lantiq,rcu`, the FPI crossbar register block, and child devices represented below the FPI bus node.

## Risks
The comment says RCU configuration is optional, but the code returns an error if the phandle lookup fails. Missing or wrong `lantiq,offset-endianness` prevents child population. Crossbar changes affect bus behavior globally.

## Test and Build Signals
Runtime signals include successful probe, RCU bit update, disabled FPI burst bit, and child devices appearing. Negative tests should cover missing RCU phandle and missing offset property.

# Research: sources/linux/drivers/hwmon/ltq-cputemp.c

## Purpose
This platform driver exposes the Lantiq VR9 v1.2 CPU temperature sensor through hwmon. It reads temperature bits from the CGU GPHY1 configuration register.

## Important APIs/Data Structures
There is no private data structure. `ltq_cputemp_enable()` and `ltq_cputemp_disable()` manipulate `CGU_TEMP_PD` in `CGU_GPHY1_CR`. `ltq_read()` converts the 9-bit temperature field into millidegrees Celsius. The hwmon interface is described by `ltq_chip_info`.

## Control Flow
Probe first checks `ltq_soc_type()` and only continues on `SOC_TYPE_VR9_2`. It registers a managed cleanup action to disable the sensor, enables the sensor, and registers the hwmon device. Reads extract bits 17:9, multiply by 0.5 C steps, apply the -38.0 C offset, and scale to millidegrees.

## Dependencies
The driver depends on Lantiq SoC CGU accessors from `<lantiq_soc.h>`, platform-device binding, hwmon core APIs, and OF matching.

## Integration Points
The OF compatible is `"lantiq,cputemp"`. The driver registers one `temp1_input` style hwmon temperature channel plus chip thermal-zone registration support.

## Risks
The driver is hard-gated to one SoC revision, so compatible nodes on other variants fail probe. The cleanup action is registered before enabling, which is correct for managed disable but means later probe failures disable the sensor. Register bit definitions must match the SoC manual.

## Test/Build Signals
Tests should verify probe rejection on non-VR9 v1.2 SoCs, temperature conversion from representative register values, managed disable on removal/probe failure, and hwmon thermal-zone registration.

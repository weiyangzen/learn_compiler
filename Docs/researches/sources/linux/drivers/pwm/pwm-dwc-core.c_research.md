# Research: sources/linux/drivers/pwm/pwm-dwc-core.c

## Purpose
`pwm-dwc-core.c` implements the shared DesignWare PWM controller logic used by bus-specific bindings such as the PCI driver. It exposes eight timer channels per controller.

## Important APIs/Data Structures
- `struct dwc_pwm` stores MMIO base, input clock period in nanoseconds, and per-timer suspend context.
- `dwc_pwm_alloc()` allocates an eight-channel PWM chip and installs DesignWare ops.
- `__dwc_pwm_configure_timer()` writes low/high load counts and timer control bits.
- `dwc_pwm_ops` provides `.apply` and `.get_state`.

## Control Flow
Bus code calls `dwc_pwm_alloc()`, assigns `dwc->base`, and registers the chip. Apply accepts only inverted polarity. Enabling gets runtime PM when transitioning from disabled, computes low and high counts from duty and period, disables the timer, writes load count registers, sets user/PWM mode, and enables according to requested state. Disabling clears enable and drops runtime PM when the cached state was enabled. Get-state temporarily resumes the device, reads control and load counts, reconstructs period/duty, and releases runtime PM.

## Dependencies
The core depends on the PWM framework, runtime PM, MMIO helpers declared in `pwm-dwc.h`, and the module namespace `dwc_pwm`.

## Integration Points
It exports `dwc_pwm_alloc()` for transport drivers. The PCI driver in this work item imports the namespace and provides base address, device lifetime, and PM context.

## Risks
The driver hardcodes `clk_ns = 10`, so it assumes a 100 MHz timer input. Hardware cannot represent zero high or zero low time; counts must be at least one clock period. Only inverted polarity is accepted because of the timer output semantics. Runtime PM reference balance depends on cached PWM state transitions.

## Test/Build Signals
Build requires `CONFIG_PWM_DWC_CORE`. Runtime tests through a bus driver should cover duty/period count bounds, inverted-polarity enforcement, get-state reconstruction, runtime PM get/put balance, and all eight timer offsets.

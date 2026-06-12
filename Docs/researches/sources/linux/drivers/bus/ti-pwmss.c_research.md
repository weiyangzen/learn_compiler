# Research: sources/linux/drivers/bus/ti-pwmss.c

## Purpose

This file is a minimal TI PWM Subsystem bus driver. It enables runtime PM for the PWMSS parent node and populates all child devices underneath it.

## Important APIs/Data Structures

- `pwmss_probe()` contains the full functional behavior.
- `pwmss_of_match[]` binds the driver to `ti,am33xx-pwmss`.
- `pwmss_remove()` only disables runtime PM.

## Control Flow

- Probe enables runtime PM on the PWMSS device.
- It then calls `of_platform_populate()` to create child devices beneath the subsystem node.
- If child population fails, probe logs `"no child node found"` and returns the failure code.
- Remove disables runtime PM.

## Dependencies

- Runtime PM.
- OF child-device population through `of_platform_populate()`.

## Integration Points

- Child eCAP/eHRPWM/eQEP-style PWMSS subdevices depend on this parent bus to be instantiated.
- The parent runtime-PM state is enabled before child population, so child drivers can rely on a PM-enabled ancestor.

## Risks

- The driver is intentionally generic and does not perform any clock or reset sequencing beyond enabling runtime PM, so hardware that needs more than that would require a more specific bus driver.
- The error message for failed `of_platform_populate()` assumes missing child nodes, but the underlying failure could also be a deeper platform-device creation error.

## Test/Build Signals

- Build signal: module registration via `module_platform_driver(pwmss_driver)`.
- Runtime signal: successful probe should create child devices under the PWMSS node.
- Failure signal: child-population errors are returned directly after logging.

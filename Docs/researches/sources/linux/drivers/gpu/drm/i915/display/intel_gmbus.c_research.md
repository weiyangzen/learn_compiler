# Research: sources/linux/drivers/gpu/drm/i915/display/intel_gmbus.c

## Purpose
Implements Intel GMBUS I2C adapters used for DDC, panel, Type-C, and HDCP communication. It maps platform-specific pins to GPIO/GMBUS registers, supports hardware GMBUS transfers with interrupt/poll waits, falls back to GPIO bit-banging, and registers Linux I2C adapters.

## Important APIs/Data Structures
- `struct intel_gmbus` wraps an `i2c_adapter`, force-bit state, GMBUS0 config, GPIO register, bit-bang algorithm data, and display pointer.
- Pin maps (`gmbus_pins*`) describe platform/PCH-specific names and GPIO lines.
- Public APIs: `intel_gmbus_setup()`, `intel_gmbus_teardown()`, `intel_gmbus_is_valid_pin()`, `intel_gmbus_get_adapter()`, `intel_gmbus_force_bit()`, `intel_gmbus_is_forced_bit()`, `intel_gmbus_reset()`, `intel_gmbus_irq_handler()`, and `intel_gmbus_output_aksv()`.
- I2C hooks are `gmbus_algorithm` and `gmbus_lock_ops`.

## Control Flow
Setup selects MMIO base, initializes global mutex/waitqueue, allocates an adapter per valid pin, configures hardware and bit-bang algorithms, and registers with I2C core. Transfers acquire GMBUS power, then use bit-banging if forced or hardware GMBUS otherwise. Hardware transfers program GMBUS0/1/3/5, handle index cycles, chunk reads/writes by hardware byte-count limits, wait for ready/wait/idle, generate STOP, clear NAK/errors, retry first-message NAK once, and return `-EAGAIN` to trigger bit-bang fallback after timeout.

## Dependencies
Uses Linux I2C core and bit algorithm, waitqueues, polling helpers, DRM HDCP constants, i915 display power domains, MMIO accessors, display/PCH/platform workarounds, parent IRQ state, and GMBUS register macros.

## Integration Points
Used by connector probing/EDID, HDCP Aksv output, display encoder shutdown paths, and any i915 display code needing an I2C adapter for a GMBUS pin. IRQ handler wakes transfer waiters.

## Risks
GMBUS is timing/error-sensitive. NAK handling must distinguish absent devices from slow responders to preserve EDID retry behavior. Some pins or platforms require forced bit-banging or clock-gating workarounds. The `force_bit` counter includes a retry flag in the high bit, so increment/decrement misuse can break fallback state.

## Test/Build Signals
Build requires I2C, DRM HDCP helper, and i915 display power/register support. Runtime signals include registered adapters named `i915 gmbus ...`, successful EDID/DDC reads, HDCP Aksv writes, fallback logs on hardware timeout, no wait idle timeouts, and IRQ wakeups when enabled.

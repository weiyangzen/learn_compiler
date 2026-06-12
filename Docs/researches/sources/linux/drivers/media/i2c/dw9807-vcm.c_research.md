# Research: sources/linux/drivers/media/i2c/dw9807-vcm.c

## Purpose
This file implements a V4L2 lens voice-coil motor driver for the Dongwoon DW9807 focus actuator. It exposes an absolute-focus control, registers a lens subdevice, polls actuator status before DAC writes, and performs smooth powerdown/powerup focus ramps in system and runtime PM callbacks.

## Important APIs/Data Structures
- `struct dw9807_device` stores the V4L2 control handler, subdev, and last requested focus value.
- Register constants cover control, DAC MSB/LSB, status, mode, and resonance registers.
- `dw9807_i2c_check()` writes the status address then reads one status byte with raw I2C transfers.
- `dw9807_set_dac()` waits until status is non-busy using `readx_poll_timeout()`, then writes a three-byte command containing MSB and LSB focus data.
- V4L2 control ops expose `V4L2_CID_FOCUS_ABSOLUTE`; subdev internal ops hook open/close into runtime PM.

## Control Flow
Probe allocates state, initializes the I2C V4L2 subdev, marks it as a devnode, creates the focus control, initializes a zero-pad lens media entity, registers the async subdev, and enables runtime PM.

Focus changes save `current_val`, poll the actuator until it can accept a write, and then write the DAC registers. Suspend steps focus down to zero and writes control register `0x01` to power down. Resume writes control register `0x00` to power on and steps back up toward the saved focus value.

Open resumes the device; close drops the runtime-PM usage count. Remove disables runtime PM and unregisters/cleans up the V4L2 subdev and media entity.

## Dependencies
- Linux I2C raw transfer APIs, delay, iopoll, ACPI header inclusion, runtime PM, and module APIs.
- V4L2 controls and media entity/device helpers.
- Firmware matching through OF compatible strings.

## Integration Points
- Matches `dongwoon,dw9807-vcm` and an older `dongwoon,dw9807` compatibility string kept only for old firmware.
- Exposes a `MEDIA_ENT_F_LENS` entity and `V4L2_CID_FOCUS_ABSOLUTE` for camera pipelines.
- Uses system sleep and runtime PM callbacks for the same focus-ramp and control-register power sequence.

## Risks
- There is no explicit regulator or GPIO handling in this file, so board-level power must be handled outside this driver or by always-on supplies.
- Polling status before each DAC write avoids writing while busy, but timeout reports `-EBUSY` and leaves focus state potentially different from `current_val`.
- Raw I2C status reads and writes depend on exact adapter behavior; short positive transfers are not checked as strictly as some other VCM drivers.
- The older compatible string is explicitly discouraged for new firmware, but still binds.

## Test/Build Signals
- Compile signals include OF match table and runtime/system PM callbacks.
- Probe-time validation includes focus control creation, media entity init, async subdev registration, and runtime PM activation.
- Runtime validation includes successful status polling, focus DAC writes, suspend/resume ramping, and power control register writes.

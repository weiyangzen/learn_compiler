# Research: sources/linux/drivers/w1/slaves/w1_smem.c

## Purpose
`w1_smem.c` registers simple 64-bit ROM memory families for devices such as DS2401, DS2411, and DS1990 variants. It provides family registration only; the generic w1 slave attributes expose the ROM identity.

## Important APIs/data structures
- `W1_FAMILY_SMEM_01`: family id `0x01`.
- `W1_FAMILY_SMEM_81`: family id `0x81`.
- Two `struct w1_family` instances without custom family ops.
- `w1_smem_init()` and `w1_smem_fini()`: manual multi-family registration.

## Control flow
- Init registers family `0x01`, then family `0x81`.
- If the second registration fails, the first family is unregistered before returning the error.
- Exit unregisters both families.
- Because no `fops` are supplied, attached slaves use only generic w1 core attributes such as `name` and `id`.

## Dependencies
- Generic w1 family registration.
- Module init/exit infrastructure.

## Integration points
- Allows the w1 core to bind ROM-only devices to a named family instead of the default fallback family.
- Module aliases support family autoload for both `0x01` and `0x81`.
- No custom sysfs groups or binary files are created.

## Risks
- The absence of family ops is intentional; adding custom behavior would change the minimal ABI.
- Registration failure handling must preserve symmetry across the two family ids.
- Users expecting memory payload access may be confused: these are ROM identity devices only in this driver.

## Test/build signals
- Module aliases: `w1-family-0x01` and `w1-family-0x81`.
- Runtime signal: slaves with those family ids bind without default-family warning.
- Generic slave files `name` and `id` are available from the core.

# Research: sources/linux/arch/mips/loongson2ef/fuloong-2e/reset.c

## Purpose
- Implements the minimal Fuloong 2E board-side reboot preparation hook.

## Important APIs/Data Structures
- `mach_prepare_reboot()` toggles bit 2 in `LOONGSON_GENCFG` to generate the board reset pulse.
- `mach_prepare_shutdown()` is intentionally empty because generic poweroff handling does not need extra board setup.

## Control Flow
- Restart preparation is a two-step clear/set on the same configuration bit; shutdown is a no-op.

## Dependencies
- Called from the common reset code before firmware jump or poweroff paths.

## Integration Points
- Provides the board-specific implementation behind the weak/common restart and shutdown framework.

## Risks
- The reset sequence is entirely hardware-specific; if the bit semantics changed, reboot would silently fail.

## Test/Build Signals
- The only meaningful runtime signal is a successful warm reboot on Fuloong 2E hardware.

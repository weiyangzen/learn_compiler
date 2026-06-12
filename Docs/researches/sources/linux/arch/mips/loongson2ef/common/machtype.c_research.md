# Research: sources/linux/arch/mips/loongson2ef/common/machtype.c

## Purpose
- Maps firmware or command-line machine identification to the internal `mips_machtype` used by the Loongson 2E/2F port.

## Important APIs/Data Structures
- `system_types[]` translates enum machine IDs to user-facing names such as Fuloong, Yeeloong, and NAS variants.
- `prom_init_machtype()` parses `machtype=` from `arcs_cmdline` and falls back to the weak board override `mach_prom_init_machtype()`.

## Control Flow
- The code starts from `LOONGSON_MACHTYPE`, optionally extracts a `machtype=` token, and scans the static type-name table for a substring match.

## Dependencies
- Depends on boot command-line state and the weak board hook implemented by files such as `lemote-2f/machtype.c`.

## Integration Points
- Its result drives later selection in UART, reset, suspend, and board-device registration logic.

## Risks
- Substring-based matching is permissive and can misclassify if names overlap; missing command-line hints force board heuristics.

## Test/Build Signals
- Boot-time `get_system_type()` output and board-specific behavior such as serial port choice are the strongest runtime checks.

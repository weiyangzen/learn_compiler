# Research: sources/linux/drivers/char/ipmi/ipmi_plat_data.h

## Purpose
This header defines the compact platform-description contract used to synthesize IPMI platform devices. It gives discovery code one normalized structure and one helper prototype for passing SI or SSIF topology into shared platform-device creation logic.

## Important APIs and Data Structures
- `enum ipmi_plat_interface_type`: distinguishes `IPMI_PLAT_IF_SI` from `IPMI_PLAT_IF_SSIF`.
- `struct ipmi_plat_data`:
  - `iftype`: top-level transport family.
  - `type`: SI subtype such as KCS/SMIC/BT for SI transports.
  - `space`: SI address space or SSIF interface number semantics, depending on transport.
  - `addr`, `regspacing`, `regsize`, `regshift`, `irq`, `slave_addr`, `addr_source`: hardware geometry and provenance fields.
- `ipmi_platform_add()`: declaration for turning the structure into a registered `platform_device`.

## Control Flow
- This header itself has no executable control flow. Its role is to standardize the data path from discovery/provisioning code into `ipmi_plat_data.c`.
- Callers populate `struct ipmi_plat_data` based on firmware tables, module parameters, hotplug strings, or platform-specific probing, then pass it to `ipmi_platform_add()`.

## Dependencies
- `<linux/ipmi.h>` for `enum ipmi_addr_src`.
- Consumer code also implicitly depends on SI constants from `ipmi_si.h` because `type` and `space` are interpreted using SI enums in SI callers.

## Integration Points
- Included by hardcoded-interface setup, hotmod setup, and platform-creation helpers.
- Serves as the schema boundary between discovery layers and platform driver instantiation.

## Risks
- The structure intentionally overloads some fields between SI and SSIF semantics (`type`, `space`), so misuse by callers can create subtly invalid devices.
- There is no in-structure validation or tagging beyond `iftype`; correctness relies on each producer populating the right field subset.

## Test/Build Signals
- Build signal: small shared header included by several IPMI discovery files; breakage here would fan out quickly at compile time.
- Practical validation comes from successful platform device creation and downstream probing when producers fill the structure for hardcoded, hotmod, or other synthesized devices.

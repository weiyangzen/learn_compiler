# Research: sources/linux/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn401/dcn401_soc_and_ip_translator.h

## Purpose
This header declares the DCN401 SOC/IP translator constructor and the reusable DCN401 bounding-box update helpers.

## Important APIs/Data Structures
- `dcn401_construct_soc_and_ip_translator()` installs the DCN401 translator callbacks.
- `dcn401_get_soc_bb()` fills a DML2 SOC bounding box.
- `dcn401_update_soc_bb_with_values_from_clk_mgr()`, `dcn401_update_soc_bb_with_values_from_vbios()`, and `dcn401_update_soc_bb_with_values_from_software_policy()` expose staged update helpers.
- Included types come from `core_types.h`, `dc.h`, `clk_mgr.h`, `soc_and_ip_translator.h`, and DML2 SOC parameter headers.

## Control Flow
The header has no executable flow. It defines the callable surface used by the generic translator factory and by later DCN revisions that reuse DCN401 update logic.

## Dependencies
The declarations depend on DC core types, clock bandwidth parameters, SOC/IP translator types, and `struct dml2_soc_bb`/`struct dml2_configuration_options`.

## Integration Points
`soc_and_ip_translator.c` calls the constructor for `DCN_VERSION_4_01`. `dcn42_soc_and_ip_translator.c` includes this header to reuse VBIOS and software-policy update functions. Other DML2 setup code can call `dcn401_get_soc_bb()` if directly constructing DCN401 data.

## Risks
The helper functions are shared across revisions, so changing their behavior can affect DCN42 as well as DCN401. Signature drift against the C implementation or the translator function table breaks compilation.

## Test/Build Signals
Successful compilation of both DCN401 and DCN42 translator files confirms the shared declarations match their implementations and consumers. Runtime signals are covered by the corresponding C-file behavior.

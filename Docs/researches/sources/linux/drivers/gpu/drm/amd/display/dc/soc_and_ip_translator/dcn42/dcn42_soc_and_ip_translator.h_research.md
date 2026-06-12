# Research: sources/linux/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn42/dcn42_soc_and_ip_translator.h

## Purpose
This header declares the DCN42 SOC/IP translator constructor and direct SOC bounding-box getter.

## Important APIs/Data Structures
- `dcn42_construct_soc_and_ip_translator(struct soc_and_ip_translator *soc_and_ip_translator)` installs DCN42 callbacks.
- `dcn42_get_soc_bb(struct dml2_soc_bb *soc_bb, const struct dc *dc, const struct dml2_configuration_options *config)` fills a DCN42 SOC bounding box.
- Included headers provide DC core, clock manager, DML SOC parameter, and translator types.

## Control Flow
The header has no executable flow. It exposes the implementation entry points used by the generic translator factory and any direct DCN42 SOC BB consumer.

## Dependencies
It depends on `core_types.h`, `dc.h`, `clk_mgr.h`, `dml_top_soc_parameter_types.h`, and `soc_and_ip_translator.h`. The implementation also requires DCN42 bounding-box data and shared DCN401 helpers.

## Integration Points
`soc_and_ip_translator.c` calls the constructor for `DCN_VERSION_4_2`. DCN42 DML2 setup can call `dcn42_get_soc_bb()` either through the translator callback table or directly.

## Risks
Any mismatch between this declaration and the implementation breaks compile-time linkage. Direct callers must respect the implementation's FPU expectations and provide valid `dc`, `soc_bb`, and configuration pointers.

## Test/Build Signals
Successful compilation of the generic and DCN42 translator sources confirms declaration consistency. Runtime behavior is validated through DCN42 SOC BB and IP capability retrieval.

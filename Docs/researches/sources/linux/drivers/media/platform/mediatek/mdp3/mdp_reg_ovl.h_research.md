# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_reg_ovl.h

## Purpose
Defines MDP3 OVL block register offsets and masks.

## Important APIs/Data Structures
Offsets cover enable, ROI size, datapath control, source control, layer 0 control, and layer 0 source size.

## Control Flow
No executable flow exists. OVL ops enable relay behavior and program layer/source dimensions from SCP config.

## Dependencies
No includes; pure constants.

## Integration Points
Included by `mtk-mdp3-comp.c` OVL operations.

## Risks
OVL can affect routing and layer composition; incorrect source/ROI size programming can clip or misplace output.

## Test/Build Signals
MT8195 pipelines using OVL validate the register definitions.

# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_reg_color.h

## Purpose
Defines MDP3 COLOR block register offsets and masks.

## Important APIs/Data Structures
Constants cover main window coordinates, start/control, interrupt enable, output select, internal input width/height, and color-matrix enable registers.

## Control Flow
No executable flow exists. COLOR component ops reset matrix enables, enable interrupts, select outputs, and program frame/sub-frame dimensions.

## Dependencies
No includes; pure register-map header.

## Integration Points
Included by `mtk-mdp3-comp.c` for CMDQ writes.

## Risks
Start and output-select masks control multiple functions; wrong values can leave COLOR bypassed or route output incorrectly.

## Test/Build Signals
Compile plus MT8195 COLOR path image tests and interrupt/event completion validate behavior.

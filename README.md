# 25:1 Cycloidal Drive for NEMA 17

A compact, custom two-disc cycloidal gearbox designed around a NEMA 17 stepper motor. The SOLIDWORKS assembly includes separate gearbox components, reference bearings and fasteners, and motor geometry.

![Cutaway of the gearbox during the CAD motion study](images/motion-cutaway.png)

[Watch the CAD motion video](motion.mp4)

## Design

| Feature | Design value |
| --- | --- |
| Reduction | 25:1, output rotates opposite to input |
| Cycloidal discs | 2 discs, indexed 180° apart |
| Disc lobes and stationary pins | 25 lobes and 26 pins |
| Eccentricity | 0.40 mm |
| Motor mounting pattern | 31 × 31 mm |
| Mounting footprint | 42 × 42 mm |

This is a custom design inspired by the Cricket Drive MK II mounting envelope. Its internal dimensions and parts were designed for this project.

## Files

- [CAD/CD25_Cricket_Custom_NEMA17.SLDASM](CAD/CD25_Cricket_Custom_NEMA17.SLDASM) is the complete reference assembly.
- [CAD/CD25_Cricket_Custom_Motion.SLDASM](CAD/CD25_Cricket_Custom_Motion.SLDASM) is the equation-driven assembly for changing the input angle.
- [CAD](CAD/) contains the separate SOLIDWORKS parts, motor reference, bearing envelopes, and fastener models. Keep the files together so the assembly can resolve its references.
- [motion.mp4](motion.mp4) shows a cutaway animation based on the CAD geometry and a geometric contact path.

## Viewing motion

Open the motion assembly in SOLIDWORKS, choose **Tools → Equations**, edit the global variable `InputAngle` in degrees, and rebuild. At 90° input the nominal output rotation is −3.6°. InputAngle 9000° represents 25 input turns and one reverse output turn. The mates use an ideal equation-driven ratio.

## Validation and manufacturing

The saved motion assembly was reopened and checked at 101 input positions across 25 turns. An independent rigid-geometry contact calculation followed 1,801 positions over the same range and returned one reverse output turn. Sampled native interference checks covered 10 positions.

The geometric output free range is approximately 3.17–3.34°. Three modeled motor mounting threads show small intersections with the screw cores and need checking against the actual motor. The design has not been physically tested for load, torque, life, or print fit. Verify tolerances, bearing fits, material strength, and clearances on a prototype before manufacturing or use under load.

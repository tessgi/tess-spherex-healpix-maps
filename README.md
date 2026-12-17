# tess-spherex-healpix-maps

This repository contains the code to create [HEALPix](https://healpix.sourceforge.io/) maps of sky coverage for NASA's TESS and SPHEREx missions. Each pixel in the map gives the number of SPHEREx observations or TESS sectors that overlap that location on the sky. These maps are used in our TESS-SPHEREx Tutorial Series, available [here](INSERT_LINK).

The notebook `create_healpix_maps.ipynb` contains the code to create the HEALPix maps. It can be used to create updated maps as the missions progress. The maps are saved as Flexible Image Transport System (FITS) files in the `healpix_maps` directory, and plots are available in the `figs` directory.

<p align="center">
  <img alt="TESS sky coverage" src="figs/sector_1-110_tess_sky_map.png" width="45%">
&nbsp; &nbsp; &nbsp; &nbsp;
  <img alt="SPHEREx sky coverage" src="figs/2025-05-01_to_2026-11-23_spherex_sky_map.png" width="45%">
</p>
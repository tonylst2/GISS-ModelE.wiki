![](https://www.giss.nasa.gov/tools/modelE/gfx/modele_200x200.png)

GISS GCM ModelE

Since 2004, the GISS series of coupled atmosphere-ocean models have used a framework called ModelE, which provides the ability to simulate many different configurations of Earth System Models — including interactive atmospheric chemistry, aerosols, carbon cycle and other tracers, as well as the standard atmosphere, ocean, sea ice and land surface components. As the model has developed, we have used different version numbers to denote progress, as documented below.

Circular logo for GISS ModelE
Download
Model versions used for the CMIP5 and CMIP6 simulations are available via [nightly snapshots](https://simplex.giss.nasa.gov/snapshots/) in the source code repository, including frozen branches associated with specific CMIP versions. However, users should be aware that such snapshots are presented 'as is' and are not necessarily suitable for publication-quality experiments.

Please let us know if you intend to use this code by subscribing to [our mailing list](https://lists.nasa.gov/mailman/listinfo/giss-gcm-users-l). We will then keep you (very occasionally) informed about code patches and possible improvements to the configuration.

Guidelines for Use of Model Code
Our code is freely available for download and use. Note however, that this is a work in progress and many people contribute to its development. It's important to state how much the group effort — in all the different aspects of modeling — has contributed to progress. From the people who conceive of new developments, the people who code them, the people that apply the model to new science questions, the people who find the inevitable bugs, to those who do the data processing and analyse the diagnostics, all are essential to keeping the project viable. This should be reflected on when deciding on co-authorship and acknowledgments.

The authorship for the main papers, describing the overall model development and the historical and future simulations contributions to CMIP, is very inclusive. Other basic description papers for new developments (chemistry, ocean biology, aerosols etc.) also aim to be inclusive of all relevant contributions. Not every subsequent paper needs to include everyone that contributed to any part of the model, but judging the level of contribution and how it should be acknowledged can be tricky and can lead to unnecessary complications. Authors need to work these things out individually, but some general considerations are worth thinking about:

If people make substantive contributions to the idea for a paper, the work, the discussion or the writing, they should be co-authors.
'Honorary' co-authorship for group leads/PIs, if the previous conditions don't hold, is not encouraged.
If people help you out with setting-up or running models, providing an analysis program, a calculation, or some light editing, or processing the output etc., they should (at least) be acknowledged, and should also be considered for co-authorship.
If you are building off developments that have already been published, then obviously you should reference the relevant papers, but if you are using new functionality that has not yet been described in the literature, it's probably best to discuss this with the developers directly about their expectations even if they did not directly help with your paper. The use of substantial unpublished functionality, even if modified, without acknowledgement or discussion, is strongly discouraged.
These are just guidelines and should not be taken as being definitive. Determining whether a contribution is substantive is inevitably subjective. But if there are any judgement calls to be made, try and make them in discussion with the people involved. That usually heads off any issues that might arise later. Overall, we should strive not to take the group efforts for granted or inadvertently give that impression. Time taken to acknowledge other people's contributions is often time well invested and costs nothing.

Broader community standards on authorship are also evolving, for instance as discussed in [COPE (2019)](https://publicationethics.org/files/COPE_DD_A4_Authorship_SEPT19_SCREEN_AW.pdf), and we should strive to abide by these norms too.

ModelE Documentation
Documentation is included in the distribution (under directory doc/) and is included below for reference. The User Guide includes discussion of [system requirements](https://simplex.giss.nasa.gov/gcm/doc/UserGuide/System_requirements.html) and [configuration](https://simplex.giss.nasa.gov/gcm/doc/UserGuide/Configuring_modelE_on_your_machine.html) of the distribution for any new system. For further details, see the [User Guide's index](https://simplex.giss.nasa.gov/gcm/doc/UserGuide/index.html).

Other available documentation includes:

[ModelE Reference Manual](https://simplex.giss.nasa.gov/gcm/doc/ModelDescription/) ([AR4 version](https://www.giss.nasa.gov/tools/modelE/ar4/modelE_ar4.html))
[HOW-TO document for the GCM](https://simplex.giss.nasa.gov/gcm/doc/HOWTO/) ([AR4 version](https://www.giss.nasa.gov/tools/modelE/ar4/HOWTO_ar4.html))
[Options for running the GISS GCM](https://simplex.giss.nasa.gov/gcm/doc/UserGuide/)
General Documentation
Model documentation in the literature is usually by component, with only occasional general papers on the whole system. The most recent general papers about the ModelE CMIP6 specification and results are given in the following articles:

Kelley, M., G.A. Schmidt, L. Nazarenko, S.E. Bauer, R. Ruedy, G.L. Russell, A.S. Ackerman, I. Aleinov, M. Bauer, R. Bleck, V. Canuto, G. Cesana, Y. Cheng, T.L. Clune, B.I. Cook, C.A. Cruz, A.D. Del Genio, G.S. Elsaesser, G. Faluvegi, N.Y. Kiang, D. Kim, A.A. Lacis, A. Leboissetier, A.N. LeGrande, K.K. Lo, J. Marshall, E.E. Matthews, S. McDermid, K. Mezuman, R.L. Miller, L.T. Murray, V. Oinas, C. Orbe, C. Pérez García-Pando, J.P. Perlwitz, M.J. Puma, D. Rind, A. Romanou, D.T. Shindell, S. Sun, N. Tausnev, K. Tsigaridis, G. Tselioudis, E. Weng, J. Wu, and M.-S. Yao, 2020: [GISS-E2.1: Configurations and climatology](https://pubs.giss.nasa.gov/abs/ke01200v.html). J. Adv. Model. Earth Syst., 12, no. 8, e2019MS002025, doi:10.1029/2019MS002025.
Bauer, S.E., K. Tsigaridis, G. Faluvegi, M. Kelley, K.K. Lo, R.L. Miller, L. Nazarenko, G.A. Schmidt, and J. Wu, 2020: [Historical (1850-2014) aerosol evolution and role on climate forcing using the GISS ModelE2.1 contribution to CMIP6](https://pubs.giss.nasa.gov/abs/ba02600k.html). J. Adv. Model. Earth Syst., 12, no. 8, e2019MS001978, doi:10.1029/2019MS001978.
Miller, R.L., G.A. Schmidt, L. Nazarenko, S.E. Bauer, M. Kelley, R. Ruedy, G.L. Russell, A. Ackerman, I. Aleinov, M. Bauer, R. Bleck, V. Canuto, G. Cesana, Y. Cheng, T.L. Clune, B. Cook, C.A. Cruz, A.D. Del Genio, G.S. Elsaesser, G. Faluvegi, N.Y. Kiang, D. Kim, A.A. Lacis, A. Leboissetier, A.N. LeGrande, K.K. Lo, J. Marshall, E.E. Matthews, S. McDermid, K. Mezuman, L.T. Murray, V. Oinas, C. Orbe, C. Pérez García-Pando, J.P. Perlwitz, M.J. Puma, D. Rind, A. Romanou, D.T. Shindell, S. Sun, N. Tausnev, K. Tsigaridis, G. Tselioudis, E. Weng, J. Wu, and M.-S. Yao, 2021: [CMIP6 historical simulations (1850-2014) with GISS-E2.1](https://pubs.giss.nasa.gov/abs/mi05520v.html). J. Adv. Model. Earth Syst., 13, no. 1, e2019MS002034, doi:10.1029/2019MS002034.
Rind, D., C. Orbe, J. Jonas, L. Nazarenko, T. Zhou, M. Kelley, A. Lacis, D. Shindell, G. Faluvegi, G. Russell, M. Bauer, G. Schmidt, A. Romanou, and N. Tausnev, 2020: [GISS Model E2.2: A climate model optimized for the middle atmosphere — Model structure, climatology, variability and climate sensitivity](https://pubs.giss.nasa.gov/abs/ri02010y.html). J. Geophys. Res. Atmos., 125, no. 10, e2019JD032204, doi:10.1029/2019JD032204.
Articles related to the CMIP5-era models are available here:

Schmidt, G.A., M. Kelley, L. Nazarenko, R. Ruedy, G.L. Russell, I. Aleinov, M. Bauer, S.E. Bauer, M.K. Bhat, R. Bleck, V. Canuto, Y.-H. Chen, Y. Cheng, T.L. Clune, A. Del Genio, R. de Fainchtein, G. Faluvegi, J.E. Hansen, R.J. Healy, N.Y. Kiang, D. Koch, A.A. Lacis, A.N. LeGrande, J. Lerner, K.K. Lo, E.E. Matthews, S. Menon, R.L. Miller, V. Oinas, A.O. Oloso, J.P. Perlwitz, M.J. Puma, W.M. Putman, D. Rind, A. Romanou, M. Sato, D.T. Shindell, S. Sun, R.A. Syed, N. Tausnev, K. Tsigaridis, N. Unger, A. Voulgarakis, M.-S. Yao, and J. Zhang, 2014: [Configuration and assessment of the GISS ModelE2 contributions to the CMIP5 archive](https://pubs.giss.nasa.gov/abs/sc02500z.html). J. Adv. Model. Earth Syst., 6, no. 1, 141-184, doi:10.1002/2013MS000265.
Shindell, D.T., O. Pechony, A. Voulgarakis, G. Faluvegi, L. Nazarenko, J.-F. Lamarque, K. Bowman, G. Milly, B. Kovari, R. Ruedy, and G. Schmidt, 2013: [Interactive ozone and methane chemistry in GISS-E2 historical and future climate simulations](https://pubs.giss.nasa.gov/abs/sh05600u.html). Atmos. Chem. Phys., 13, 2653-2689, doi:10.5194/acp-13-2653-2013.
Kim, D., A. Del Genio, and M.-S. Yao, 2011. [Moist Convection scheme in ModelE2](https://www.giss.nasa.gov/tools/modelE/docs/kim_moistconvection.pdf), Technical note (PDF).
Miller, R.L., G.A. Schmidt, L.S. Nazarenko, N. Tausnev, S.E. Bauer, A.D. Del Genio, M. Kelley, K.K. Lo, R. Ruedy, D.T. Shindell, I. Aleinov, M. Bauer, R. Bleck, V. Canuto, Y.-H. Chen, Y. Cheng, T.L. Clune, G. Faluvegi, J.E. Hansen, R.J. Healy, N.Y. Kiang, D. Koch, A.A. Lacis, A.N. LeGrande, J. Lerner, S. Menon, V. Oinas, C. Pérez García-Pando, J.P. Perlwitz, M.J. Puma, D. Rind, A. Romanou, G.L. Russell, M. Sato, S. Sun, K. Tsigaridis, N. Unger, A. Voulgarakis, M.-S. Yao, and J. Zhang, 2014: [CMIP5 historical simulations (1850-2012) with GISS ModelE2](https://pubs.giss.nasa.gov/abs/mi08910y.html). J. Adv. Model. Earth Syst., 6, no. 2, 441-477, doi:10.1002/2013MS000266.
Nazarenko, L., G.A. Schmidt, R.L. Miller, N. Tausnev, M. Kelley, R. Ruedy, G.L. Russell, I. Aleinov, M. Bauer, S. Bauer, R. Bleck, V. Canuto, Y. Cheng, T.L. Clune, A.D. Del Genio, G. Faluvegi, J.E. Hansen, R.J. Healy, N.Y. Kiang, D. Koch, A.A. Lacis, A.N. LeGrande, J. Lerner, K.K. Lo, S. Menon, V. Oinas, J.P. Perlwitz, M.J. Puma, D. Rind, A. Romanou, M. Sato, D.T. Shindell, S. Sun, K. Tsigaridis, N. Unger, A. Voulgarakis, M.-S. Yao, and J. Zhang, 2015: [Future climate change under RCP emission scenarios with GISS ModelE2](https://pubs.giss.nasa.gov/abs/na08200a.html). J. Adv. Model. Earth Syst., 7, no. 1, 244-267, doi:10.1002/2014MS000403.
Earlier articles relating to the CMIP3-era models are as follows:

Schmidt, G.A., R. Ruedy, J.E. Hansen, I. Aleinov, N. Bell, M. Bauer, S. Bauer, B. Cairns, V. Canuto, Y. Cheng, A. Del Genio, G. Faluvegi, A.D. Friend, T.M. Hall, Y. Hu, M. Kelley, N.Y. Kiang, D. Koch, A.A. Lacis, J. Lerner, K.K. Lo, R.L. Miller, L. Nazarenko, V. Oinas, J.P. Perlwitz, Ju. Perlwitz, D. Rind, A. Romanou, G.L. Russell, Mki. Sato, D.T. Shindell, P.H. Stone, S. Sun, N. Tausnev, D. Thresher, and M.-S. Yao 2006. [Present day atmospheric simulations using GISS ModelE: Comparison to in-situ, satellite and reanalysis data](https://pubs.giss.nasa.gov/abstracts/2006/Schmidt_etal_1.html). J. Climate 19, 153-192.
Aleinov, I., and G.A. Schmidt 2006. [Water isotopes in the GISS ModelE land surface scheme](https://pubs.giss.nasa.gov/abstracts/2006/Aleinov_Schmidt.html). Global Planet. Change 51, 108-120, doi:10.1016/j.gloplacha.2005.12.010.
Koch, D., G.A. Schmidt, and C.V. Field 2006. [Sulfur, sea salt and radionuclide aerosols in GISS ModelE](https://pubs.giss.nasa.gov/abstracts/2006/Koch_etal.html). J. Geophys. Res. 111, D06206, doi:10.1029/2004JD005550.
Miller, R.L., R.V. Cakmur, J.P. Perlwitz, I.V. Geogdzhayev, P. Ginoux, K.E. Kohfeld, D. Koch, C. Prigent, R. Ruedy, G.A. Schmidt, and I. Tegen 2006. [Mineral dust aerosols in the NASA Goddard Institute for Space Sciences ModelE atmospheric general circulation model](https://pubs.giss.nasa.gov/abstracts/2006/Miller_etal.html). J. Geophys. Res. 111, D06208, doi:10.1029/2005JD005796.
Shindell, D.T., G. Faluvegi, N. Unger, E. Aguilar, G.A. Schmidt, D.M. Koch, S.E. Bauer, and R.L. Miller, 2006: [Simulations of preindustrial, present-day, and 2100 conditions in the NASA GISS composition and climate model G-PUCCINI](https://pubs.giss.nasa.gov/cgi-bin/abstract.cgi?id=sh07300k). Atmos. Chem. Phys., 6, 4427-4459, doi:10.5194/acp-6-4427-2006.
More documentation is available within the distribution. Please let us know if any of the information in these files is out-of-date or otherwise incomplete. NOTE: we are updating the documentation — please excuse any out-of-date information.

Source Code Repository
[View source code in the repository](https://simplex.giss.nasa.gov/cgi-bin/gitweb.cgi?p=modelE.git;a=summary) (access limited to approved users within the nasa.gov domain) for latest updates. This link allows you to view all the source files currently in the central Git repository together with their older versions. You can also make comparisons between different versions of the same file.

CMIP Model Configurations and Descriptions
CMIP6 Configuration and Description
The description of planned configurations for the GISS contributions to the CMIP6 archive can be found [here](https://data.giss.nasa.gov/modelE/cmip6/). As this project develops and as output data is made available through ESGF and elsewhere, this page is where updates will be posted.

CMIP5 Configuration and Description
The description of configurations for the GISS contributions to the CMIP5 archive can be found [here](https://data.giss.nasa.gov/modelE/cmip5/). Initial and boundary condition files for these configurations (and many others) can be downloaded from the [NCCS portal](http://portal.nccs.nasa.gov/GISS_modelE/modelE_input_data/).

Output from the CMIP5 simulations is available via the Earth System Grid Federation (ESGF) nodes at [NASA GSFC](http://esgf.nccs.nasa.gov/) and [LLNL](https://pcmdi9.llnl.gov/). There is also direct web access to our data (email us for details).

CMIP3 Configuration and Description
GISS submitted a number of different configurations to the [CMIP3 model data repository at PCMDI](http://www-pcmdi.llnl.gov/ipcc/about_ipcc.php). Information about the configurations and about updates and the known issues are provided on [ModelE CMIP3 simulations page](https://data.giss.nasa.gov/modelE/ar4/).

The frozen version of the ModelE code used for CMIP3 simulations and the controls for model description papers is denoted as ModelE1 (internal version number 3.0, dated Feb. 1, 2004). This code can be freely downloaded (as a 1.2 MB gzip-ed tar file) from [modelE1.tar.gz](https://data.giss.nasa.gov/pub/modelE/modelE1.tar.gz).

Boundary and initial conditions for the CMIP3 version can be downloaded from [fixed.tar.gz](https://data.giss.nasa.gov/pub/modelE/fixed.tar.gz) (191 MB). This is a large amount of data due to things like transient 3-D aerosol concentrations etc. A wider selection of input data (encompassing many different configurations, but mainly for a more up-to-date codebase are available [on the NCCS Dataportal](http://portal.nccs.nasa.gov/GISS_modelE/). There are more variants of this data available internally, so if you do not find the configuration you'd like, let us know and we may be able to help you.

If you require any further details on these configurations, please read the submitted papers, or contact us as described below.

Other ModelE Simulations
The results of various ModelE simulations conducted by GISS scientists may be found in the [Datasets section](https://data.giss.nasa.gov/modelE/) of the GISS website.

Contacts
Please address all inquiries about the ModelE code to:

[Dr. Gavin Schmidt](https://www.giss.nasa.gov/staff/gschmidt.html)
NASA Goddard Institute for Space Studies
2880 Broadway, New York, NY 10025 USA
[gavin.a.schmidt@nasa.gov](mailto:gavin.a.schmidt@nasa.gov)
Note: PDF documents require the free [Adobe Reader](http://get.adobe.com/reader/) or compatible viewing software to be viewed.
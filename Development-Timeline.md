Here's the pipeline development timeline as found in the [overall SOXS build schedule](https://github.com/thespacedoctor/soxs-pipeline/blob/master/planning/SOXS-Build-Schedule.pdf) (as of July 10, 2019, see page 6):

[![](https://live.staticflickr.com/65535/48249821706_4a0972da53_o.png)](https://live.staticflickr.com/65535/48249821706_4a0972da53_o.png)

Using the above schedule as a scaffold, here's a proposed higher-resolution development timeline.

[![](https://live.staticflickr.com/65535/48355488036_0395930322_b.jpg)](https://live.staticflickr.com/65535/48355488036_0395930322_b.jpg)

<!--- MARKUP USED TO GENERATE THE SCREENGRAB ABOVE - MERMAID DOESN'T WORK IN GITHUB
```mermaid
gantt
       dateFormat  YYYY-MM-DD
       axisFormat %b %Y
       title SOXS Pipeline Development Timeline  
		 

       section DEVELOPMENT STAGES
       Research                :active,    milestone1, 2019-07-01, 2019-10-11
       Design                  :  milestone2, 2019-09-16 , 2019-12-19
       Implementation v0.5     :  milestone3, 2020-01-07 , 2020-05-01
       Testing  v0.5           :  milestone4, 2020-05-04 , 2020-05-22
       Deployment  v0.5        :  milestone5, 2020-05-25 , 2020-05-29
		 Implementation v1.0     :  milestone6, 2020-06-10 , 2020-11-27
       Testing v1.0            :  milestone7, 2020-11-30 , 2020-12-18
       Deployment v1.0         :  milestone8, 2020-12-21 , 2020-12-23
       Public Release v1.x     :  milestone9, 2021-01-04 , 2021-09-24

		 section DEADLINES
		 v0.5 Release :	active, 2020-05-29, 2d
		 v1.0 Release :	active, 2020-12-23, 2d
		 v1.x Public Release   :	active, 2021-09-24, 2d

       section INSTRUMENTATION STAGES
       System AIT :crit, done, 2019-05-19, 2021-02-26
		 Commissioning :crit, done, 2021-03-01, 2021-09-24
       

		 section INSTRUMENTATION MILESTONES
       Calibration Unit at Padua     :crit, done, 2019-09-20, 2d
       Common Path @Padua          :crit, done, 2020-03-06, 2d
       A&G Camera @Padua           :crit, done, 2020-04-10, 2d
       Platform @Padua             :crit, done, 2020-04-17, 2d
       Instrument Software Release   :crit, done, 2020-05-22, 2d
       UV-VIS Spectrograph @Padua    :crit, done, 2020-06-12, 2d
       ETC Release                   :crit, done, 2020-07-31, 2d
       NIR Spectrograph @Padua       :crit, done, 2020-09-18, 2d
       P2 API Client Release         :crit, done, 2020-10-20, 2d
       PA Europe                     :crit, done, 2021-02-26, 2d
       Shipment to Chile             :crit, done, 2021-03-15, 2d
       SOXS @La Silla              :crit, done, 2021-04-21, 2d
       PA Chile                      :crit, done, 2021-09-24, 2d
```
-->

## Milestones, Projects and Tasks

The [`DEVELOPMENT STAGES` in the above chart are mapped against github milestones in this repo](https://github.com/thespacedoctor/soxs-pipeline/milestones?direction=asc&sort=due_date&state=open); projects and tasks (issues) can then be assigned to specific milestones.

[![](https://live.staticflickr.com/65535/48355655547_9b4fb9b9e1_o.png)](https://live.staticflickr.com/65535/48355655547_9b4fb9b9e1_o.png)

<!--- MARKUP USED TO GENERATE THE SCREENGRAB ABOVE - MERMAID DOESN'T WORK IN GITHUB
```mermaid
graph LR
    id1[Milestone]
	 id2[Project]
	 id3[Task]
	 id3--\>id1
	 id3--\>id2
	 id2--\>id1
```
-->

More on SOXS Pipeline [milestones](https://github.com/thespacedoctor/soxs-pipeline/wiki/Milestones), [projects](https://github.com/thespacedoctor/soxs-pipeline/wiki/Projects) and [tasks](https://github.com/thespacedoctor/soxs-pipeline/wiki/Tasks)